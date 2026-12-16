--- 
title: warnings
hide_title: false
hide_table_of_contents: false
keywords:
  - warnings
  - connections
  - fivetran
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the warnings resource in the fivetran connections service using SQL"
custom_edit_url: null
image: /img/stackql-fivetran-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>warnings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="warnings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="fivetran.connections.warnings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>ISO 8601 timestamp of the most recent occurrence of this warning type for the connection. (example: 2024-03-17T12:31:40.870504Z)</td>
</tr>
<tr>
    <td><CopyableCode code="message" /></td>
    <td><code>string</code></td>
    <td>Human-readable plain-text description of the warning with remediation guidance. (example: Fivetran has detected that the following tables must be re-synced.)</td>
</tr>
<tr>
    <td><CopyableCode code="title" /></td>
    <td><code>string</code></td>
    <td>Human-readable warning title. (example: Resync Table Warning)</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Machine-readable warning type identifier. (example: resync_table_warning)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-connection_id"><code>connection_id</code></a></td>
    <td><a href="#parameter-cursor"><code>cursor</code></a>, <a href="#parameter-limit"><code>limit</code></a></td>
    <td>Retrieve all active warnings for a connection. Each warning corresponds to a warning type currently active for the connection and includes a full plain-text description with remediation guidance.</td>
</tr>
<tr>
    <td><a href="#dismiss"><CopyableCode code="dismiss" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-connection_id"><code>connection_id</code></a></td>
    <td></td>
    <td>Dismisses active warnings for a connection. If `warning_types` is provided, only the provided types are dismissed.&lt;br /&gt;If `warning_types` is omitted or empty, all active warnings for the connection are dismissed.&lt;br /&gt;&lt;br /&gt;Validation is performed before any warnings are dismissed. If any value in `warning_types` is unrecognized or null,&lt;br /&gt;the entire request is rejected with 400 and no warnings are dismissed.&lt;br /&gt;&lt;br /&gt;Dismissed warnings may reappear on the next sync if the underlying issue is not resolved.&lt;br /&gt;</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-connection_id">
    <td><CopyableCode code="connection_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the connection. Retrieve it from the `id` field in the &#91;List All Connections&#93;(https:​//fivetran.com/docs/rest-api/api-reference/connections/list-connections) response, or from the `id` field returned when you &#91;Create a Connection&#93;(https:​//fivetran.com/docs/rest-api/api-reference/connections/create-connection).</td>
</tr>
<tr id="parameter-cursor">
    <td><CopyableCode code="cursor" /></td>
    <td><code>string</code></td>
    <td>Paging cursor, &#91;read more about pagination&#93;(https:​//fivetran.com/docs/rest-api/pagination)</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int32)</code></td>
    <td>Number of records to fetch per page. Accepts a number in the range 1..1000; the default value is 100.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Retrieve all active warnings for a connection. Each warning corresponds to a warning type currently active for the connection and includes a full plain-text description with remediation guidance.

```sql
SELECT
created_at,
message,
title,
type
FROM fivetran.connections.warnings
WHERE connection_id = '{{ connection_id }}' -- required
AND "limit" = '{{ limit }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="dismiss"
    values={[
        { label: 'dismiss', value: 'dismiss' }
    ]}
>
<TabItem value="dismiss">

Dismisses active warnings for a connection. If `warning_types` is provided, only the provided types are dismissed.&lt;br /&gt;If `warning_types` is omitted or empty, all active warnings for the connection are dismissed.&lt;br /&gt;&lt;br /&gt;Validation is performed before any warnings are dismissed. If any value in `warning_types` is unrecognized or null,&lt;br /&gt;the entire request is rejected with 400 and no warnings are dismissed.&lt;br /&gt;&lt;br /&gt;Dismissed warnings may reappear on the next sync if the underlying issue is not resolved.&lt;br /&gt;

```sql
EXEC fivetran.connections.warnings.dismiss 
@connection_id='{{ connection_id }}' --required 
@@json=
'{
"warning_types": "{{ warning_types }}"
}'
;
```
</TabItem>
</Tabs>
