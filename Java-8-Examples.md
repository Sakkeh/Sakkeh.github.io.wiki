### Factorial
  
`public int factorial(int n) { `    
              <b>`return IntStream.rangeClosed(2, n).reduce(1, (a, b) -> a * b); `    </b>
`} `
  