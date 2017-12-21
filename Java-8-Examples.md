### Factorial

import java.util.stream.*;
public class Factorial {
  public int factorial(int n) {
    return IntStream.rangeClosed(2, n).reduce(1, (a, b) -> a * b);
  }
}