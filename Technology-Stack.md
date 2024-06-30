This section covers the technology used in the Notecards user interface and briefly shows how they are used

# [React Native](https://reactnative.dev/)
* JavaScript library for building user interfaces
* React Native code can be deployed on both iOS and Android mobile platforms
* Provides platform agnostic native components like `View`, `Text`, and `Image` that map directly to the platform's native UI building blocks
* Created and maintained by Meta. React Native is supported by a large community resulting in an abundance of resources, libraries, and tools available to help with development

# [Expo](https://expo.dev/)
* Used to create universal native apps with React that run on Android, iOS, and the web
* Integrating the Expo ecosystem with a React Native application makes running local code on different mobile platforms easy
* Expo is the recommended framework to build React Native apps by React Native
#### Use:
* Download the Expo CLI on your development environment
* Download Expo Go on the desired client environment (Android, iOS)
* Running `npx expo start` starts the development server
* Open the Expo Go app on your device and navigate to the specified endpoint where you'll find your application running

# [React Navigation](https://reactnavigation.org/)
* React navigation provides the functionality for routing throughout the application
* I made the mistake of not integrating authentication into the application while configuring the React Navigation layout. This resulted in some work arounds involving React Navigation that possibly could have been avoided
* React Navigation provides different types of navigators used to define and manage the navigation structure. The primary types of navigators are: stack, tab, and drawer. With the stack navigator, each new screen is placed on top of the stack. The drawer navigator renders a navigation drawer on the side of the screen which can be opened and closed. The tab navigator lets you switch between different routes via tabs.
* The Notecards application uses both the stack navigator and as well as a drawer navigator that is nested inside a stack navigator

<p align="center">
  <img
    src="https://github.com/jakewhite8/Notecards/assets/5599320/d91ab114-da6d-4103-82a1-98b1f24be35a"
    height="700"/>
</p>

* The header bar throughout the application is configured via React Navigation's stack component
```html
<Stack.Screen
    name="Details"
    component={Details}
    options={ ({ route }) => ({ 
        title: route.params.name,
        headerRight: () => (
            <DeleteButton />
        )
    }) } />
```

# [React Native Elements](https://reactnativeelements.com/)
* Cross platform React Native UI toolkit
* Used within the Notecard application to provide styling consistency
* Some of the React Native Elements used: Button, Card, Dialog, Divider, Floating Action Button, Icon, Input, List Item, Switch, Search Bar
* The main selling point of this library for me was it's ThemeProvider which enables large scale theming. React Native Elements provides an easy way to implement light and dark themes. As seen in App.tsx:
```jsx
import { createTheme, ThemeProvider } from '@rneui/themed';
const theme = createTheme({
  lightColors: {
    primary: '#e7e7e8',
    primaryBackground: '#faebd7',
    secondaryBackground: '#ffcd94',
    tertiaryBackground: '#65737e',
    error: '#f0360e',
    primaryText: '#3b444b',
    secondaryText: '#946b2d',
    primaryButton: '#f7a583',
    icon: '#3b444b'
  },
  darkColors: {
    primary: '#000',
    primaryBackground: '#3b444b',
    secondaryBackground: '#36454f',
    tertiaryBackground: '#c0c5ce',
    error: '#be2a0a',
    primaryText: '#faebd7',
    secondaryText: '#65737e',
    primaryButton: '#946b2d',
    icon: '#faebd7'
  },
  mode: 'dark',
});

function App() {
  return (
    <SafeAreaProvider>
      <ThemeProvider theme={theme}>
        <AppStateProvider>
          <RootNavigator />
        </AppStateProvider>
      </ThemeProvider >
    </SafeAreaProvider>
  )
}
```
* The colors for each "theme set" are defined within a "theme object" that is passed to the ThemeProvider component. The ThemeProvider component then wraps the entire app. This provides it's child components access to the desired color scheme as seen below:
```jsx
import useTheme from '@rneui/themed';
const { theme } = useTheme();
return (
  <View style={[styles.container, {backgroundColor: theme.colors.secondaryBackground}]}>
    <Text style={{color: theme.colors.primaryText}}>{newTitle}</Text>
  </View>
)
``` 