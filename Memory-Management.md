# Memory Block

## 64-bit OS
<table>
  <tr>
    <td width="64" rowspan="2">status</td>
    <td width="128" rowspan="2">size</td>
    <td width="768" colspan="6">data</td>
    <td width="128" rowspan="2">Block*</td>
  </tr>
  <tr>
    <td width="128">parent</td>
    <td width="128">left</td>
    <td width="128">right</td>
    <td width="128">next</td>
    <td width="128">previous</td>
    <td width="128">...</td>
  </tr>
  <tr>
    <td width="64">32b</td>
    <td width="128">64b</td>
    <td width="128">64b</td>
    <td width="128">64b</td>
    <td width="128">64b</td>
    <td width="128">64b</td>
    <td width="128">64b</td>
    <td width="128">?</td>
    <td width="128">64b</td>
  </tr>
</table>

## 32-bit OS
<table>
  <tr>
    <td width="64" rowspan="2">status</td>
    <td width="128" rowspan="2">size</td>
    <td width="768" colspan="6">data</td>
    <td width="128" rowspan="2">Block*</td>
  </tr>
  <tr>
    <td width="128">parent</td>
    <td width="128">left</td>
    <td width="128">right</td>
    <td width="128">next</td>
    <td width="128">previous</td>
    <td width="128">...</td>
  </tr>
  <tr>
    <td width="64">32b</td>
    <td width="128">32b</td>
    <td width="128">32b</td>
    <td width="128">32b</td>
    <td width="128">32b</td>
    <td width="128">32b</td>
    <td width="128">32b</td>
    <td width="128">?</td>
    <td width="128">32b</td>
  </tr>
</table>