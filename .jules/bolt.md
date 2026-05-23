## 2024-05-23 - Prevent unnecessary re-renders in Zustand
**Learning:** Components subscribing to a Zustand store without selectors will re-render on *any* store update.
**Action:** When components read multiple properties from a Zustand store, use `useShallow` from `zustand/react/shallow` along with a selector returning an object. For single properties, just use a single property selector.
