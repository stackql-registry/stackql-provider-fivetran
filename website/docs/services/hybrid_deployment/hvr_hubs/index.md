--- 
title: hvr_hubs
hide_title: false
hide_table_of_contents: false
keywords:
  - hvr_hubs
  - hybrid_deployment
  - fivetran
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the hvr_hubs resource in the fivetran hybrid_deployment service using SQL"
custom_edit_url: null
image: /img/stackql-fivetran-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>hvr_hubs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="hvr_hubs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="fivetran.hybrid_deployment.hvr_hubs" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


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
    <td><a href="#register"><CopyableCode code="register" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-fingerprint"><code>fingerprint</code></a>, <a href="#parameter-hub_server_url"><code>hub_server_url</code></a></td>
    <td></td>
    <td>Register a new hub within your Fivetran account.</td>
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
</tbody>
</table>

## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="register"
    values={[
        { label: 'register', value: 'register' }
    ]}
>
<TabItem value="register">

Register a new hub within your Fivetran account.

```sql
EXEC fivetran.hybrid_deployment.hvr_hubs.register 
@@json=
'{
"fingerprint": "{{ fingerprint }}", 
"port": {{ port }}, 
"hub_server_url": "{{ hub_server_url }}"
}'
;
```
</TabItem>
</Tabs>
