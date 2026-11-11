## Background

> For the purposes of this example, we'll use a store provider and a router provider, but the same approach applies to any other provider.

When testing React projects, it's common to render components inside mocked Providers so the test environment accurately simulates how the app behaves in production. The challenge is that not every component or hook needs the same providers: one may depend on a Redux store, another on a router, and another on both.

To handle this, the official documentation of several libraries recommends creating helper utilities such as `setupWithStore`, `setupWithRouter`, `renderWithStore`, and `renderWithRouter`, or combinations of them when multiple providers are required. While this works at first, the number of combinations grows quickly, and the setup of our tests ends up looking something like this:

<img width="520" height="311" alt="image" src="https://github.com/user-attachments/assets/5fe8b542-9fea-49cb-bb2a-50816829df6b" />

## Code Example

React Testing Library (RTL) provides a feature called Custom Render, which lets you extend the default render function in a global and centralized way. See the [official documentation](https://testing-library.com/docs/react-testing-library/setup/#custom-render) for more details.

```ts
// test/utils/providers.tsx

interface AllProvidersProps extends PropsWithChildren {
  store: AppStore
  router: ReturnType<typeof createTestRouter>
}

export const AllProviders = ({ children, store, router }: AllProvidersProps) => (
  <Provider store={store}>
    <RouterProvider router={router}>{children}</RouterProvider>
  </Provider>
)
```

```ts
// test/utils/rtl.tsx

interface ProviderOptions {
  preloadedState?: PreloadedState
  store?: AppStore
  routes?: (rootRoute: AnyRoute) => AnyRoute[]
  initialLocation?: string
}

interface ExtendedRenderOptions
  extends Omit<RenderOptions, 'wrapper'>,
    ProviderOptions {}

interface ExtendedRenderHookOptions<Props>
  extends Omit<RenderHookOptions<Props>, 'wrapper'>,
    ProviderOptions {}

const setupProviders = ({
  preloadedState = {},
  store = setupStore(preloadedState),
  routes,
  initialLocation = '/',
}: ProviderOptions = {}) => {
  const router = createTestRouter(routes, initialLocation)

  const Wrapper = ({ children }: { children: ReactNode }) => (
    <AllProviders store={store} router={router}>
      {children}
    </AllProviders>
  )

  return { Wrapper, store, router }
}

const customRender = (
  ui: ReactElement,
  {
    preloadedState,
    store,
    routes,
    initialLocation,
    ...renderOptions
  }: ExtendedRenderOptions = {},
) => {
  const { Wrapper, ...providers } = setupProviders({
    preloadedState,
    store,
    routes,
    initialLocation,
  })

  return {
    ...providers,
    user: userEvent.setup(),
    ...render(ui, { wrapper: Wrapper, ...renderOptions }),
  }
}

const customRenderHook = <Result, Props>(
  hook: (initialProps: Props) => Result,
  {
    preloadedState,
    store,
    routes,
    initialLocation,
    ...renderHookOptions
  }: ExtendedRenderHookOptions<Props> = {},
) => {
  const { Wrapper, ...providers } = setupProviders({
    preloadedState,
    store,
    routes,
    initialLocation,
  })

  return {
    ...providers,
    ...renderHook(hook, { wrapper: Wrapper, ...renderHookOptions }),
  }
}

export * from '@testing-library/react'
export { customRender as render }
export { customRenderHook as renderHook }
```

To use it, simply replace the import from the library with the path to your custom render:

```diff
- import { render, renderHook } from '@testing-library/react';
+ import { render, renderHook } from 'test/utils/rtl.tsx';
```

This approach is especially useful because:

- It allows components to render with preconfigured providers, avoiding code duplication
- Each test can override or extend the default configuration as needed
- Provider configuration is centralized in a single module, so changes propagate to every test without modifying them individually
- Only the import path changes, so existing tests keep working

## References

https://testing-library.com/docs/react-testing-library/setup

https://redux.js.org/usage/writing-tests

https://tanstack.com/router/latest/docs/how-to/setup-testing