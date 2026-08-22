## Problem
Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since 1966, when designers at Letraset and James Mosley, the librarian at St Bride Printing Library in London, took a 1914 Cicero translation and scrambled it to make dummy text for Letraset's Body Type sheets. It has survived not only many decades, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised thanks to these sheets and more recently with desktop publishing software like Aldus PageMaker and Microsoft Word including versions of Lorem Ipsum.

## Real-World Analogy
Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since 1966, when designers at Letraset and James Mosley, the librarian at St Bride Printing Library in London, took a 1914 Cicero translation and scrambled it to make dummy text for Letraset's Body Type sheets. It has survived not only many decades, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised thanks to these sheets and more recently with desktop publishing software like Aldus PageMaker and Microsoft Word including versions of Lorem Ipsum.

```ts
interface UserResponseDTO {
  user_id: number;
  first_name: string;
  last_name: string;
  created_at: string;
}

// Tipo que tu app realmente usa
interface User {
  id: number;
  firstName: string;
  lastName: string;
  createdAt: Date;
}

class UserAdapter {
  static toDomain(dto: UserDTO): User { ... }
  static toDTO(user: User): UserDTO { ... }
}

// uso
const user = UserAdapter.toDomain(response.data);
```

Inspiration taken from: https://refactoring.guru/design-patterns/adapter