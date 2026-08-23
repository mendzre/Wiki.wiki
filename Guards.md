## Background

In Angular, guards are functions that control whether a user can navigate to or leave a particular route. Although this pattern is native to Angular's routing system, the same concept can be adapted to React applications.

## Code Example

```ts
import React from "react";
import { Navigate, Outlet } from "react-router-dom";
import { useAuth } from "../hooks";

const AuthGuard: React.FC = () => {
  const { isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
};

export default AuthGuard;
```

Guards allow us to centralize logic and keep it reusable throughout the app — and that reusability is what makes them so versatile. The example above focuses on routing access, since that's the reason guards were originally created for Angular, but their usefulness extends far beyond that. A few other common scenarios where guards shine:
- Restricting access to components/routes based on the user's role (e.g., general user vs. admin)
- Hiding or exposing components/routes depending on whether the user is a guest
- When handling multiple clients with different UI changes or theming, gating components/routes by tenant
- Toggling components/routes visibility based on feature flags
- Limiting access based on subscription plan or billing status (e.g., free vs. premium tiers)
- Enabling or disabling components/routes depending on device or environment (e.g., mobile-only features, dev vs. production)

## References

https://angular.dev/guide/routing/route-guards