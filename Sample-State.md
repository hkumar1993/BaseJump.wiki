```javascript
{
  entities: {
    company: {
      // The project with type `company` that currentUser belongs to
      id: 10,
      name: 'Johns Homemade Dough',
      description: 'Important information for all employees'
    },
    teams: {
      // All projects with type 'team' that currentUser belongs to
      12: {
        id: 12,
        name: 'Executives',
        description: 'C-level administration'
      },
      15: {
        id: 15,
        name: 'Finance',
        description: 'Handling finances of the company'
      }
    }
    projects: {
      // All projects with type 'project' that currentUser belongs to
      21: {
        id: 21,
        name: ''
      }
    }
  },

  session: {
    currentUser: {
      id: 5,
      name: 'John Doe',
      email: 'john@doe.com'
    }
  }
}
```
