# React Native Beginner → Moderate Roadmap

This repository is a guided learning path to help you move from **beginner** to **moderate** in React Native by building incremental projects.

## 1) Foundations (Week 1–2)

### Environment setup
- Install Node.js (LTS)
- Install Expo CLI (`npx create-expo-app` flow)
- Install Android Studio (Android emulator) and/or Xcode (iOS simulator)
- Install VS Code + useful extensions (ESLint, Prettier, React Native Tools)

### Core JavaScript refresh
- Variables, functions, arrays, objects
- ES6+: destructuring, spread/rest, template literals
- Async JavaScript: promises, `async/await`, `try/catch`
- Modules and imports/exports

### React essentials
- Components and JSX
- Props vs state
- Hooks: `useState`, `useEffect`, `useMemo`, `useCallback`
- Component composition and reusability

---

## 2) React Native Basics (Week 2–3)

### Core components
- `View`, `Text`, `Image`
- `ScrollView`, `FlatList`
- `TextInput`, `Pressable`
- Safe area handling

### Styling and layout
- `StyleSheet.create`
- Flexbox (`flexDirection`, `justifyContent`, `alignItems`, `flex`)
- Spacing, typography, responsive basics

### Navigation
- Stack navigation
- Bottom tabs
- Passing route params

---

## 3) Incremental Projects

### Project 1: Profile Card App (Very Beginner)
**Goal:** Build confidence with UI and components.  
**Skills:**
- Static UI layout
- Reusable `ProfileCard` component
- Basic image + text styling

**Deliverables:**
- Home screen showing 3 profile cards
- Clean spacing, alignment, and typography

---

### Project 2: To-Do App (Beginner)
**Goal:** Learn state updates and list rendering.  
**Skills:**
- Add/delete tasks
- Input handling with `TextInput`
- Conditional rendering for empty state

**Deliverables:**
- Task list with add and delete actions
- Empty-state message when no tasks exist
- Basic validation (no empty tasks)

---

### Project 3: Notes App with Local Storage (Beginner+)
**Goal:** Learn CRUD and persistence.  
**Skills:**
- Create/read/update/delete notes
- Persist data with AsyncStorage
- Custom hook for storage logic

**Deliverables:**
- Notes list + note editor
- Data persists after app restart

---

### Project 4: Weather/News App (Intermediate)
**Goal:** Learn API integration and robust data handling.  
**Skills:**
- Fetch remote data (`fetch` or `axios`)
- Loading and error states
- Retry + pull-to-refresh
- Search/filter results

**Deliverables:**
- Searchable weather/news results screen
- Error fallback and retry button
- Refreshable data list

---

### Project 5: Expense Tracker (Intermediate)
**Goal:** Build a practical multi-screen app.  
**Skills:**
- Multi-screen flow with navigation
- Add/edit/delete transactions
- Category and date filtering
- Local persistence

**Deliverables:**
- Transaction CRUD screens
- Monthly summary and category breakdown
- Filter controls

---

### Project 6 (Optional Capstone): E-commerce Lite
**Goal:** Combine all prior skills in one app.  
**Skills:**
- Product list and detail flow
- Cart + checkout state management
- Global state (Context API or Redux Toolkit)
- API-backed catalog

**Deliverables:**
- Product browsing and cart flow
- Checkout summary screen
- Polished UI and reusable components

---

## 4) Intermediate Topics to Master (Week 6–10)
- API patterns and request lifecycle management
- Forms + validation (`react-hook-form` + `yup`)
- Nested navigation patterns
- Performance basics (`FlatList` optimization, memoization)
- Better UX states (empty/loading/error/offline)

---

## 5) Final Moderate-Level Skills (Week 11–12)
- Native features: camera, location, notifications
- Testing: Jest + React Native Testing Library
- Debugging: React DevTools, Flipper
- Release basics: Android/iOS build and distribution overview

---

## Suggested 12-Week Pacing
- **Weeks 1–2:** Foundations + Project 1  
- **Weeks 3–4:** RN basics + Project 2  
- **Weeks 5–6:** Storage/forms + Project 3  
- **Weeks 7–8:** APIs/navigation + Project 4  
- **Weeks 9–10:** State/performance + Project 5  
- **Weeks 11–12:** Capstone + testing + deployment

---

## Milestone Checklist
- [ ] Complete setup and JS/React refresh
- [ ] Finish Project 1 (UI fundamentals)
- [ ] Finish Project 2 (state + lists)
- [ ] Finish Project 3 (CRUD + storage)
- [ ] Finish Project 4 (APIs + resilience)
- [ ] Finish Project 5 (multi-screen architecture)
- [ ] Build optional capstone project
- [ ] Add tests for at least 2 projects
- [ ] Run and verify on emulator/device