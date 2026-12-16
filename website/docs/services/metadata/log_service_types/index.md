--- 
title: log_service_types
hide_title: false
hide_table_of_contents: false
keywords:
  - log_service_types
  - metadata
  - fivetran
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the log_service_types resource in the fivetran metadata service using SQL"
custom_edit_url: null
image: /img/stackql-fivetran-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>log_service_types</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="log_service_types" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="fivetran.metadata.log_service_types" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The log service type identifier within the Fivetran system (example: datadog_log)</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>The log service name within the Fivetran system (example: Datadog)</td>
</tr>
<tr>
    <td><CopyableCode code="config" /></td>
    <td><code>string</code></td>
    <td>Metadata for configuration fields. Returned only by the endpoint for a specified log service type (opaque JSON object)</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>The description characterizing the purpose of the log service (example: Datadog is a monitoring and analytics platform)</td>
</tr>
<tr>
    <td><CopyableCode code="icon_url" /></td>
    <td><code>string</code></td>
    <td>The icon resource URL (example: https:​//fivetran.com/integrations/datadog_log/resources/datadog.png)</td>
</tr>
<tr>
    <td><CopyableCode code="icons" /></td>
    <td><code>array</code></td>
    <td>The set of additional icon resource URLs in different formats (.svg, .png). Updating this list is not a breaking change. The set of icon URLs or the icons themselves may be changed</td>
</tr>
<tr>
    <td><CopyableCode code="link_to_docs" /></td>
    <td><code>string</code></td>
    <td>The link to the log service documentation (example: https:​//fivetran.com/docs/logs/datadog)</td>
</tr>
<tr>
    <td><CopyableCode code="service_status" /></td>
    <td><code>string</code></td>
    <td>The current availability status of the log service (general_availability, beta, private_preview, sunset, development) (example: general_availability)</td>
</tr>
<tr>
    <td><CopyableCode code="service_status_updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The date (yyyy-MM-dd) the log service status was updated to the current availability status</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The log service type (Log) (example: Log)</td>
</tr>
</tbody>
</table>
</TabItem>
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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The log service type identifier within the Fivetran system (example: datadog_log)</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>The log service name within the Fivetran system (example: Datadog)</td>
</tr>
<tr>
    <td><CopyableCode code="description" /></td>
    <td><code>string</code></td>
    <td>The description characterizing the purpose of the log service (example: Datadog is a monitoring and analytics platform)</td>
</tr>
<tr>
    <td><CopyableCode code="icon_url" /></td>
    <td><code>string</code></td>
    <td>The icon resource URL (example: https:​//fivetran.com/integrations/datadog_log/resources/datadog.png)</td>
</tr>
<tr>
    <td><CopyableCode code="icons" /></td>
    <td><code>array</code></td>
    <td>The set of additional icon resource URLs in different formats (.svg, .png). Updating this list is not a breaking change. The set of icon URLs or the icons themselves may be changed</td>
</tr>
<tr>
    <td><CopyableCode code="link_to_docs" /></td>
    <td><code>string</code></td>
    <td>The link to the log service documentation (example: https:​//fivetran.com/docs/logs/datadog)</td>
</tr>
<tr>
    <td><CopyableCode code="service_status" /></td>
    <td><code>string</code></td>
    <td>The current availability status of the log service (general_availability, beta, private_preview, sunset, development) (example: general_availability)</td>
</tr>
<tr>
    <td><CopyableCode code="service_status_updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The date (yyyy-MM-dd) the log service status was updated to the current availability status</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The log service type (Log) (example: Log)</td>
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
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-service"><code>service</code></a></td>
    <td></td>
    <td>Returns metadata of configuration parameters for a specified log service type.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-cursor"><code>cursor</code></a>, <a href="#parameter-limit"><code>limit</code></a></td>
    <td>Returns all log service types that can be created via API within your Fivetran account. The metadata includes the proper log service name ('Datadog' instead of 'datadog_log'), the log service icon, and links to Fivetran resources.</td>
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
<tr id="parameter-service">
    <td><CopyableCode code="service" /></td>
    <td><code>string</code></td>
    <td>The log service type identifier within the Fivetran system</td>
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
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Returns metadata of configuration parameters for a specified log service type.

```sql
SELECT
id,
name,
config,
description,
icon_url,
icons,
link_to_docs,
service_status,
service_status_updated_at,
type
FROM fivetran.metadata.log_service_types
WHERE service = '{{ service }}' -- required
;
```
</TabItem>
<TabItem value="list">

Returns all log service types that can be created via API within your Fivetran account. The metadata includes the proper log service name ('Datadog' instead of 'datadog_log'), the log service icon, and links to Fivetran resources.

```sql
SELECT
id,
name,
description,
icon_url,
icons,
link_to_docs,
service_status,
service_status_updated_at,
type
FROM fivetran.metadata.log_service_types
WHERE "limit" = '{{ limit }}'
;
```
</TabItem>
</Tabs>
