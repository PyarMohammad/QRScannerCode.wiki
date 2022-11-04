QRScanner Code:-     npx react-native init scanupi --version 0.68.2  (iss version ke liye hain hain)

is link ke hisaab se karo :-   https://yarnpkg.com/package/react-native-qrcode-scanner 

1. yarn add react-native-qrcode-scanner

2. <uses-permission android:name="android.permission.VIBRATE"/>

3. missingDimensionStrategy 'react-native-camera', 'general'

4. npm install react-native-camera --save, npx react-native link react-native-camera

5. npm install react-native-qrcode-scanner --save, npx react-native link react-native-qrcode-scanner

6. npm install react-native-permissions --save, npx react-native link react-native-permissions

ab component main copy kar do jis main lagana hain

7. ScanUPI:-

import React, { Component } from 'react';

import {
  AppRegistry,
  StyleSheet,
  Text,
  TouchableOpacity,
  Linking
} from 'react-native';

import QRCodeScanner from 'react-native-qrcode-scanner';
import { RNCamera } from 'react-native-camera';

class App extends Component {
  onSuccess = e => {
    Linking.openURL(e.data).catch(err =>
      console.error('An error occured', err)
    );
  };

  render() {
    return (
      <QRCodeScanner
        onRead={this.onSuccess}
        flashMode={RNCamera.Constants.FlashMode.torch}
        topContent={
          <Text style={styles.centerText}>
            Go to{' '}
            <Text style={styles.textBold}>wikipedia.org/wiki/QR_code</Text> on
            your computer and scan the QR code.
          </Text>
        }
        bottomContent={
          <TouchableOpacity style={styles.buttonTouchable}>
            <Text style={styles.buttonText}>OK. Got it!</Text>
          </TouchableOpacity>
        }
      />
    );
  }
}

const styles = StyleSheet.create({
  centerText: {
    flex: 1,
    fontSize: 18,
    padding: 32,
    color: '#777'
  },
  textBold: {
    fontWeight: '500',
    color: '#000'
  },
  buttonText: {
    fontSize: 21,
    color: 'rgb(0,122,255)'
  },
  buttonTouchable: {
    padding: 16
  }
});

export default App;

