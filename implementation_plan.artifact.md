# Implementation Plan - Comprehensive UI for SpoilerShield

Enhance the current basic UI with a full feature set for managing spoiler keywords and monitoring the accessibility service status.

## User Review Required

> [!IMPORTANT]
> The app relies on an **Accessibility Service** to block spoilers. Users must manually enable this in Android Settings. The UI will provide a direct link to make this easier.

## Proposed Changes

### Data Layer

#### [NEW] [SpoilerRepository](file:///C:/Users/LENOVO/OneDrive/Documents/appxxx/app/src/main/java/com/example/spoilershield/data/SpoilerRepository.kt)
Create a repository using `SharedPreferences` to persist the list of blocked keywords.

### Service Layer

#### [MODIFY] [SpoilerAccessibilityService](file:///C:/Users/LENOVO/OneDrive/Documents/appxxx/app/src/main/java/com/example/spoilershield/SpoilerAccessibilityService.kt)
Update the service to load keywords dynamically from the `SpoilerRepository` whenever an event occurs.

### UI Layer

#### [NEW] [SpoilerViewModel](file:///C:/Users/LENOVO/OneDrive/Documents/appxxx/app/src/main/java/com/example/spoilershield/ui/SpoilerViewModel.kt)
A ViewModel to manage the list of keywords and check the status of the Accessibility Service.

#### [MODIFY] [MainActivity](file:///C:/Users/LENOVO/OneDrive/Documents/appxxx/app/src/main/java/com/example/spoilershield/MainActivity.kt)
Rewrite the UI to include:
- A status header showing if the filter is active.
- A text input and "Add" button for new keywords.
- A scrollable list (LazyColumn) of blocked keywords with delete icons.

## Verification Plan

### Automated Tests
- I will verify the build succeeds after changes.
- (Optional) Add a unit test for `SpoilerRepository` if time permits.

### Manual Verification
- Deploy the app to the device.
- Add a new keyword (e.g., "Hello").
- Verify the keyword appears in the list.
- Remove a keyword.
- Open a text app (like Notepad or a browser) and type the blocked word to see if the Accessibility Service masks it (requires manually enabling the service).
