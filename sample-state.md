# State shape
```javascript
{
  entities: {
    problems: {
      byId: {
        category: "Warm-Up",
        difficulty: 1,
        id: 5,
        title: "Near Hundred",
        solved: false,
        attempted: true,
      },
      activeProblem: {
        attempted: false,
        attempts: [],
        category: "Lists",
        default_content: "def find_lowest_index(lst): # Add your code here!",
        difficulty: 1,
        id: 8,
        instructions: "Define a function called find_lowest_index that returns the index of the minimum value in a given list. The input array will have at least one element in it.",
        solution: "def find_lowest_index(lst): return lst.index(min(lst))",
        solved: false,
        title: "Find Lowest Index",
        tests: [
          {
            call: "sum13([1, 2, 2, 1])",
            expected(pin):"6",
            id:4,
            problem_id:2,
         }
       ]
    },
    results: {
      results: [
        {
          call: "sum13([1, 2, 2, 1])"
          expected: "6"
          result: 2
          pass: false
        },
      ]
    },
    profiles: {
      attempted_problems: 0
      id: 7
      solved_problems: 0
      username: "bob"
    }
  },
  authentication: {
    user: {
      email: "bob@bob.bob"
      id: 7
      username: "bob"
    }
  },
  csrf: {
    csrfToken: "IjUwMTChMDRiNGQ1NjVxODRiZjAyMDI1YmFlYTJjeGFkYjNhNmVhODAi.X6AWYw.8RSjvjhh91246MVx09Gx0ur6Xhc"
  },
  errors: {
    auth: {
      errors: ["Invalid email or password"]
    }
  }
}
```