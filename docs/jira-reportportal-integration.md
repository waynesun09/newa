# Jira-ReportPortal Integration Architecture

This document provides a comprehensive analysis of how the Jira workflow integrates with ReportPortal in the NEWA (New Errata Workflow Automation) system.

## Overview

The integration between Jira and ReportPortal in NEWA follows a sophisticated orchestration pattern that provides complete traceability from test execution to issue tracking while maintaining separation of concerns between test execution (ReportPortal) and workflow management (Jira) systems.

## Core Integration Architecture

### One-to-One Launch-Issue Mapping

- **Relationship**: Each Jira issue gets exactly one ReportPortal launch
- **Lifecycle**: Launch is created during `execute` phase, updated during `report` phase
- **Identification**: NEWA ID system provides unique linking across platforms

### NEWA ID System

The NEWA identifier system provides traceability across all components:

```
Format: "::: NEWA {action.id}: {artifact_job.id} ({builds}) :::"
Example: "::: NEWA rhel-9.5.0-beta.x86_64: erratum-12345 (kernel-5.14.0-1.el9, glibc-2.34-1.el9) :::"
```

**Components**:
- `action.id`: Test action identifier
- `artifact_job.id`: Specific job identifier  
- `builds`: Sorted list of package builds (for erratum events)
- Used in Jira issue descriptions and ReportPortal launch attributes

## Workflow Coordination

### Three-Phase Integration

#### 1. Execute Phase (`cmd_execute`)
**Location**: `newa/cli.py:1493-1680`

**Actions**:
- Creates ReportPortal launches (one per Jira issue)
- Links launches to Jira issues via URLs
- Configures TMT ReportPortal plugin environment
- Adds initial Jira comments with launch URLs
- Updates Errata Tool (optional)

**Key Code Sections**:
```python
# Launch creation (cli.py:1593-1605)
launch_uuid = rp.create_launch(launch_name, launch_description, attributes=launch_attrs)
launch_url = rp.get_launch_url(launch_uuid)
for job in jira_schedule_job_mapping[jira_id]:
    job.request.reportportal['launch_uuid'] = launch_uuid
    job.request.reportportal['launch_url'] = launch_url

# Jira comment with RP link (cli.py:1610-1627)
comment = ("NEWA has scheduled automated test recipe for this issue, test "
           f"results will be uploaded to ReportPortal launch\n{launch_url}")
jira_connection.add_comment(jira_id, comment)
```

#### 2. Testing Phase (TMT Execution)
**Location**: Test execution via Testing Farm with TMT plugin

**TMT Plugin Configuration**:
```python
# Environment variables set for TMT ReportPortal plugin (__init__.py:1236-1251)
environment = {
    'TMT_PLUGIN_REPORT_REPORTPORTAL_TOKEN': rp_token,
    'TMT_PLUGIN_REPORT_REPORTPORTAL_URL': rp_url,
    'TMT_PLUGIN_REPORT_REPORTPORTAL_PROJECT': rp_project,
    'TMT_PLUGIN_REPORT_REPORTPORTAL_UPLOAD_TO_LAUNCH': rp_launch_uuid,
    'TMT_PLUGIN_REPORT_REPORTPORTAL_LAUNCH': launch_name,
    'TMT_PLUGIN_REPORT_REPORTPORTAL_SUITE_PER_PLAN': '1',
}
```

**Data Flow**: TMT tests → Testing Farm → ReportPortal launch (automatic upload)

#### 3. Report Phase (`cmd_report`)
**Location**: `newa/cli.py:1843-2010`

**Actions**:
- Aggregates test results from all requests
- Updates ReportPortal launch descriptions with detailed results
- Adds comprehensive Jira comments with result tables
- Triggers Jira issue state transitions based on results
- Updates Errata Tool with final status (optional)

**Key Code Sections**:
```python
# Result aggregation (cli.py:1916-1953)
for job in execute_jobs:
    results[job.request.id] = {
        'id': job.request.id,
        'state': job.execution.state,
        'result': str(job.execution.result),
        'uuid': job.execution.request_uuid,
        'url': job.execution.artifacts_url,
        'plan': job.request.tmt.get('plan', ''),
        'suite_desc': job.request.reportportal.get('suite_description', '')
    }

# Jira state transitions (cli.py:1980-1992)
if execute_job.jira.transition_passed and all_tests_passed:
    issue_transition(jira_connection, execute_job.jira.transition_passed, jira_id)
elif execute_job.jira.transition_processed and all_tests_finished:
    issue_transition(jira_connection, execute_job.jira.transition_processed, jira_id)
```

## Data Structures and Classes

### Core Integration Classes

#### IssueHandler (`__init__.py:1710-2155`)
**Purpose**: Jira operations interface for specific ArtifactJob

**Key Methods**:
- `newa_id()`: Generates unique NEWA identifiers
- `connection_factory()`: Establishes Jira connection with field mapping
- Issue creation, updates, and state transitions

#### ReportPortal (`__init__.py:2161-2284`)
**Purpose**: ReportPortal API interface

**Key Methods**:
- `create_launch()`: Creates new launch with attributes
- `update_launch()`: Updates launch description and attributes
- `finish_launch()`: Finalizes launch status
- `get_launch_url()`: Generates web UI URLs

### Data Flow Through Job Types

```
Event → ArtifactJob → JiraJob → ScheduleJob → ExecuteJob
```

**Progressive Enhancement**:
- **ScheduleJob**: Contains initial ReportPortal configuration
- **ExecuteJob**: Adds launch UUID and URL after creation
- **Report Phase**: Updates with final results and URLs

## Cross-Platform Linking Mechanisms

### Jira → ReportPortal Links

**Initial Comment** (Execute phase):
```
NEWA has scheduled automated test recipe for this issue, test 
results will be uploaded to ReportPortal launch
https://reportportal.example.com/ui/#project/launches/all/12345-678-90ab
```

**Final Comment** (Report phase):
```
NEWA has imported test results to RP launch https://reportportal.example.com/ui/#project/launches/all/12345-678-90ab

3 request(s) in total:
| [1.1.1|https://testing-farm.fedoraproject.org/requests/12345] | complete | passed | /plans/basic | Basic smoke tests |
| [1.1.2|https://testing-farm.fedoraproject.org/requests/12346] | complete | failed | /plans/extended | Extended test suite |
| [1.1.3|https://testing-farm.fedoraproject.org/requests/12347] | complete | passed | /plans/security | Security validation |
```

### ReportPortal → Jira Links

**Launch Description**:
```html
[RHEL-12345](https://jira.example.com/browse/RHEL-12345): 3 request(s) in total:
<br>1.1.1: complete, passed
<br>1.1.2: complete, failed  
<br>1.1.3: complete, passed
```

**Launch Attributes**:
- `newa_statedir`: State directory path
- `erratum`: Erratum ID (for erratum events)
- Custom context variables from CLI

## State Transition Logic

### Jira Issue States

**Configuration** (`IssueTransitions`):
- `transition_passed`: Triggered when all tests pass
- `transition_processed`: Triggered when all tests finish (regardless of result)

**Logic** (`cli.py:1980-1992`):
```python
if execute_job.jira.transition_passed and all_tests_passed:
    # Transition to "passed" state (e.g., "Verified", "Closed")
    issue_transition(jira_connection, execute_job.jira.transition_passed, jira_id)
elif execute_job.jira.transition_processed and all_tests_finished:
    # Transition to "processed" state (e.g., "In Progress", "Testing Complete")
    issue_transition(jira_connection, execute_job.jira.transition_processed, jira_id)
```

### ReportPortal Launch States

**Lifecycle**:
1. **Created**: During execute phase with initial description
2. **Active**: Tests upload results via TMT plugin
3. **Finished**: Explicitly finished during report phase
4. **Updated**: Final description with aggregated results

## Configuration System

### Three-Layer Configuration

#### 1. NEWA Config (`~/.newa`)
```yaml
jira_url: https://jira.example.com
jira_token: <token>
rp_url: https://reportportal.example.com
rp_token: <token>
rp_project: project_name
```

#### 2. Issue Config (YAML with Jinja2)
```yaml
actions:
  - id: rhel-9.5.0-beta.x86_64
    assignee: "{{ erratum.reporter_email }}"
    transition_passed: "Verified"
    transition_processed: "Testing Complete"
    erratum_comment_triggers:
      - execute
      - report
```

#### 3. Recipe Config (YAML with Jinja2)
```yaml
fixtures:
  reportportal:
    launch_name: "RHEL-{{ erratum.id }}-{{ newa_id }}"
    launch_description: "Automated testing for {{ erratum.synopsis }}"
    suite_description: "{{ suite.description }}"
    launch_attributes:
      erratum_id: "{{ erratum.id }}"
      respin: "{{ erratum.current_respin }}"
```

## Error Handling and Recovery

### Empty Launch Detection
```python
def check_for_empty_launch(self, launch_uuid: str, logger: Optional[logging.Logger] = None) -> bool:
    launch_info = self.get_launch_info(launch_uuid)
    empty = bool(not launch_info.get('statistics', {}).get('executions', {}))
    if logger and empty:
        logger.warning(f'Launch {launch_uuid} seems to be empty. '
                       'TMT reportportal plugin may not be enabled or configured properly.')
    return empty
```

### State Directory Recovery
- Use `newa -P` to resume from previous state directory
- Launch UUIDs persisted in schedule job files
- Supports `--continue` flag for partial execution recovery

### Jira Connection Failures
```python
try:
    jira_connection.add_comment(jira_id, comment)
except jira.JIRAError as e:
    raise Exception(f"Unable to add a comment to issue {jira_id}!") from e
```

## Extension Points

### Custom Comment Footers
```bash
export NEWA_COMMENT_FOOTER="For support, contact: testing-team@example.com"
```

### Errata Tool Integration
```python
if (ctx.settings.et_enable_comments and 
    ErratumCommentTrigger.EXECUTE in job.jira.erratum_comment_triggers):
    et.add_comment(job.erratum.id, comment_text)
```

### Custom Launch Attributes
- CLI context variables automatically added as launch attributes
- Jinja2 templating in recipe configs allows dynamic attribute generation
- Launch attributes provide metadata for filtering and reporting

## Implementation Files

### Core Implementation
- **`newa/__init__.py`**: Data classes, API clients (`IssueHandler`, `ReportPortal`)
- **`newa/cli.py`**: Command implementations (`cmd_execute`, `cmd_report`)

### Key Methods
- **Launch Management**: `__init__.py:2168-2243`
- **TMT Configuration**: `__init__.py:1120-1175`, `1236-1251`
- **Execute Phase**: `cli.py:1493-1680`
- **Report Phase**: `cli.py:1843-2010`
- **NEWA ID Generation**: `__init__.py:1792-1813`

This integration provides a robust, traceable workflow that bridges test execution infrastructure with issue tracking while maintaining clear separation of concerns and enabling comprehensive reporting and state management.