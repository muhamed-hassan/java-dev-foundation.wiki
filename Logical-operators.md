<table>
  <tbody>
    <tr>
      <th style="width:15%">Operator</th>
      <th style="width:20%">Name</th>
      <th style="width:45%">Description</th>
      <th style="width:20%">Example</th>
    </tr>
    <tr>
      <td>&&</td>
      <td>and</td>
      <td>Returns true if both statements are true</td>
      <td>(x < 5) &&  (x < 10)</td>
    </tr>
    <tr>
      <td>||</td>
      <td>or</td>
      <td>Returns true if one of the statements is true</td>
      <td>(x < 5) || (x < 4)</td>
   </tr>
  </tbody>
</table>

***

# Example:

```
boolean isLoggedIn = true;
boolean isAdmin = false;

System.out.println("Regular user: " + (isLoggedIn && !isAdmin));
System.out.println("Has access: " + (isLoggedIn || isAdmin));
```