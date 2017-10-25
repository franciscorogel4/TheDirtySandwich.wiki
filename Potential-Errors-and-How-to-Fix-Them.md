## 1. fontfamily [font] is not a system font and has not been loaded through Expo.Font.loadAsync
* You probably imported a component from a library (eg. react-native-elements, react-navigation...)
* Find where you imported the library component and find it's associated .js file somewhere in the subdirectories of the "node_modules" directory. 
* Open the .js file and if you see "import [font] from 'react-native-vector-icons/[font]'" change it to "import [font] from '@expo/vector-icons/[font]'"

## 2. Firebase continuing to query for the same node despite specifying a different one. Also returns the same data despite node no longer being in the database.
* I have no idea...