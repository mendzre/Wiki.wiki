## Background

When working with web applications, one of the most common challenges is implementing external services. Let's imagine a scenario where our backend is a service written in Python and our frontend is an app written in TypeScript.

Python, by general convention, uses `snake_case` for its data formatting, while JS/TS uses `camelCase`. In this situation, we have two options:
1. Accept the backend data exactly as it arrives.
2. Adapt the backend data to match the standard our consuming application expects.

The first option doesn't sound too bad at first. But now imagine we also need to consume a third service written in C#. Suddenly, we have three naming conventions in play at once, and we end up in a situation where our frontend is completely dependent on the backend's shape. Every time a backend changes, our app has to change too — in every single place where that data is used.

This is where the Adapter pattern becomes especially valuable. If our frontend is the one responsible for defining what our data looks like, it no longer matters if the services change, or which service the data is coming from.

## Code Example

```ts
interface IApiUser {
  guid: string;
  created_at: string;
  updated_at: string | null;
}

interface IUser {
  guid: string;
  createdAt: string;
  updatedAt: string | null;
}

class UserAdapter {
  public static toDomain(dto: IApiUser): IUser { ... }
}
```

The example above focuses on name convention, since it's an easy problem to visualize, but the Adapter pattern is useful far beyond that. A few other common scenarios where it shines:
- Form libraries
- Outgoing requests
- Legacy API versions and migration
- Multiple data sources for the same concept

## References

https://refactoring.guru/design-patterns/adapter