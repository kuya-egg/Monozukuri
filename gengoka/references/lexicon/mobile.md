# Lexicon: mobile apps

Seed vocabulary. For movement, also read `motion.md`. Platform names differ;
say which platform a term belongs to.

## Navigation and surfaces

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| icons along the bottom | tab bar (iOS), navigation bar (Android) | top-level places, not actions |
| card slides up from the bottom | sheet (iOS), bottom sheet (Android) | |
| sheet stops halfway, then full | detents (iOS), partially expanded state (Android) | |
| goes deeper, swipe back to return | push navigation, navigation stack | a modal interrupts instead |
| big title shrinks as you scroll | large title (iOS), collapsing top app bar (Android) | |
| round button floating at the corner | floating action button (FAB) | Android convention |
| hold down for a menu | long press, context menu | |
| list of actions from the bottom | action sheet | |
| two or three choices in a pill | segmented control (iOS), segmented button (Android) | |
| first screens that explain the app | onboarding flow | |
| content goes behind the notch and bars | edge-to-edge, safe area insets | |

## Touch and feel

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| tiny buzz when you tap | haptic feedback | not a notification vibration |
| pull down to reload | pull to refresh | |
| swipe a row to delete | swipe actions | give another way to reach it |
| list stretches at the end | rubber banding, overscroll | |
| stops exactly on each card | snapping, paging | |
| button too small to hit | touch target | 44 pt on iOS, 48 dp on Android as the guideline minimum |
| easy to reach with one hand | thumb zone, reachability | |
| keyboard covers the field | keyboard avoidance | |

## Outside the app

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| live score on the lock screen | Live Activity (iOS) | the Dynamic Island is one place it shows |
| small app piece on the home screen | widget | refresh is limited by the system |
| link opens the right screen | deep link; Universal Links (iOS), App Links (Android) | |
| message from the server | push notification | a local notification needs no server |
| wakes the app without showing anything | silent push, background push | delivery is not guaranteed |
| share from another app into mine | share extension (iOS), share target (Android) | |
| ask Siri or a shortcut to do it | App Intents (iOS) | |

## Data and lifecycle

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| works with no signal | offline-first, local-first | local-first also means the user's copy is primary |
| same data on all my devices | sync, conflict resolution | the conflict rule is the hard part |
| keeps going when I leave the app | background task | time-limited by the system |
| comes back where I left off | state restoration | |
| keep passwords safe on the phone | Keychain (iOS), Keystore (Android) | not plain preferences |
| face or fingerprint unlock | biometric authentication | |
| turn a feature on without an update | feature flag, remote config | |

## Business and release

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| screen that asks to pay | paywall | hard blocks the app; soft can be dismissed |
| free, pay for more | freemium | a free trial expires |
| pay every month inside the app | auto-renewable subscription | |
| get my purchase back on a new phone | restore purchases | |
| let friends test it first | TestFlight (iOS), internal or closed testing (Android) | |
| release to a few people first | phased release (iOS), staged rollout (Android) | |
| get found in the store | app store optimization (ASO) | |
| do people come back | retention (D1, D7, D30) | |
| phones die or it freezes | crash-free rate, ANR (Android) | |
