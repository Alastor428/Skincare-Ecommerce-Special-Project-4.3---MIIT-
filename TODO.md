# TODO: Bookmark Beach/Hotel to Highlight Screen

## Plan:
- **Information Gathered:** BeachComponent & TrendingComponent have local bookmark buttons (no persist). HighlightScreen shows dummy static beaches/hotels. No shared storage. Use AsyncStorage for beaches/hotels arrays (id, title, image, type).
- **Plan:** 
  1. Create BookmarkContext with AsyncStorage hooks (add/remove beach/hotel).
  2. Update BeachComponent, TrendingComponent to use context toggleBookmark({id, title, image, type:'beach/hotel'}).
  3. Update HighlightScreen to load from context, filter tabs (Beaches/Hotels), remove dummy data.
  4. Add unbookmark in HighlightScreen cards.
- **Dependent Files:**
  - src/context/BookmarkContext.tsx (new)
  - src/components/BeachComponent/BeachComponent.tsx
  - src/components/BeachComponent/TrendingComponent.tsx
  - src/screens/MainScreens/HighlightScreen.tsx
- **Followup:** Wrap app in BookmarkProvider (RootNavigator), test bookmark → highlight list.

Approve plan to create TODO.md & start with BookmarkContext?
