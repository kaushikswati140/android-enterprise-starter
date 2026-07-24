Organizes the app by functionality. Each feature is self-contained.

feature/

login/
home/
profile/
settings/

Each feature follows the same structure:

home/

HomeScreen.kt

HomeViewModel.kt

HomeUiState.kt

HomeEvent.kt

HomeRoute.kt

Each feature should only know about its own UI and business flow.