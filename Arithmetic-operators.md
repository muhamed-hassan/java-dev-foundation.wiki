<table>
  <tbody>
    <tr>
      <th>Operator</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>+</td>
      <td>Additive operator</td>
    </tr>
    <tr>
      <td>-</td>
      <td>Subtraction operator</td>
    </tr>
    <tr>
      <td>*</td>
      <td>Multiplication operator</td>
    </tr>
    <tr>
      <td>/</td>
      <td>Division operator</td>
    </tr>
    <tr>
      <td>%</td>
      <td>Remainder operator</td>
    </tr>  
  </tbody>
</table>

# Example:

```
public class ArithmeticDemo {

    public static void main (String[] args) {

        int resultOfPlus = 1 + 2;
        System.out.println("1 + 2 = " + resultOfPlus);

        int resultOfMinus = 5 - 1;
        System.out.println("5 - 1 = " + resultOfMinus);

        int resultOfMultiply = 5 * 2;
        System.out.println("5 * 2 = " + resultOfMultiply);

        int resultOfDivideBy = 10 / 2;
        System.out.println("10 / 2 = " + resultOfDivideBy);

        int resultOfModulus = 13 % 2;
        System.out.println("13 % 2 = " + resultOfModulus);
    }
}

---------------------------------------------------------------------------------------------------

This program prints the following:

1 + 2 = 3
5 - 1 = 4
5 * 2 = 10
10 / 2 = 5
13 % 2 = 1
```