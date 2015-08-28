Data files used in this project:

__Engineering CLA+ data.csv__  
CLA+ scores, subscores, and demographic info for consenting engineering students that wrote the CLA test. Columns used:

<table>
<tr>
<td>studentid</td>
<td>year</td>
<td>score_total</td>
</tr>
</table>

__Engineering Student Info.csv__  
Engineering student info, including disciplines. Joined with CLA scores by ```studentid``` and ```year```. Columns used:

<table>
<tr>
<td>studentid</td>
<td>year</td>
<td>plan</td>
<td>course</td>
<td>semester</td>
</tr>
</table>