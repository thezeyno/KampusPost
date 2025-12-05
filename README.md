# KampusPost
BGP201-4.ÖDEV
# KampusPost – React Native Ödev 4

Bu proje, BGP 201 dersi Ödev 4 kapsamında React Native kullanılarak geliştirilmiş bir mobil uygulamadır.  
Projede **React Navigation**, **Stack Navigator**, **form yönetimi**, **API'den veri çekme** ve **FlatList ile listeleme** konuları uygulanmıştır.

---

## 1. Projenin Amacı

Bu ödevde amaç:

- Farklı ekranlar arasında **React Navigation** ile geçiş yapmak,
- **Login** ve **Register** ekranlarını oluşturmak,
- Register ekranında şifre tekrar kontrolü yapmak,
- API’den veri çekip (**https://jsonplaceholder.typicode.com/posts**) gelen verileri **HomeScreen** üzerinde listelemek,
- Konsola / DevTools’a gerekli log’ları yazarak çıktıları incelemektir.

---

## 2. Kullanılan Teknolojiler

- **React Native v0.82**
- **React Navigation (Native Stack)**
  - `@react-navigation/native`
  - `@react-navigation/native-stack`
- **react-native-screens**
- **react-native-safe-area-context**
- Geliştirme ortamı:
  - macOS
  - iOS Simulator (iPhone 17 Pro)

---

## 3. Kurulum Adımları

Proje React Native CLI ile oluşturulmuştur.

### 3.1. Bağımlılıkların kurulması

```bash
npm install
npm install @react-navigation/native @react-navigation/native-stack
npm install react-native-screens react-native-safe-area-context

İOS İÇİN POD KURULUMU
cd ios
pod install
cd ..

npx react-native run-ios


// App.tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

import LoginScreen from './components/LoginScreen';
import RegisterScreen from './components/RegisterScreen';
import HomeScreen from './components/HomeScreen';

const Stack = createNativeStackNavigator();

const App = () => {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Login">
        <Stack.Screen
          name="Login"
          component={LoginScreen}
          options={{ title: 'Giriş' }}
        />
        <Stack.Screen
          name="Register"
          component={RegisterScreen}
          options={{ title: 'Kayıt Ol' }}
        />
        <Stack.Screen
          name="Home"
          component={HomeScreen}
          options={{ title: 'Ana Sayfa' }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
};

export default App;


// components/LoginScreen.tsx
import React, { useState } from 'react';
import { View, Button, StyleSheet } from 'react-native';
import { useNavigation } from '@react-navigation/native';
import CustomInput from './CustomInput';

const LoginScreen = () => {
  const navigation = useNavigation<any>();

  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const onLoginPress = () => {
    console.log('Login values:', { email, password });
    navigation.navigate('Home');
  };

  const onRegisterPress = () => {
    navigation.navigate('Register');
  };

  return (
    <View style={styles.container}>
      <CustomInput
        placeholder="E-posta"
        value={email}
        onChangeText={setEmail}
      />
      <CustomInput
        placeholder="Şifre"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />

      <Button title="Giriş Yap" onPress={onLoginPress} />
      <Button title="Kayıt Ol" onPress={onRegisterPress} />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 16,
  },
});

export default LoginScreen;


// components/RegisterScreen.tsx
import React, { useState } from 'react';
import { View, Button, StyleSheet, Alert } from 'react-native';
import CustomInput from './CustomInput';

const RegisterScreen = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [passwordAgain, setPasswordAgain] = useState('');

  const onRegisterPress = () => {
    if (password !== passwordAgain) {
      Alert.alert('Hata', 'Şifreler uyuşmuyor!');
      return;
    }

    console.log('Kayıt başarılı', { email, password });
  };

  return (
    <View style={styles.container}>
      <CustomInput
        placeholder="E-posta"
        value={email}
        onChangeText={setEmail}
      />
      <CustomInput
        placeholder="Şifre"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />
      <CustomInput
        placeholder="Şifre Tekrar"
        value={passwordAgain}
        onChangeText={setPasswordAgain}
        secureTextEntry
      />

      <Button title="Kayıt Ol" onPress={onRegisterPress} />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 16,
  },
});

export default RegisterScreen;


// components/HomeScreen.tsx
import React, { useEffect, useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  ActivityIndicator,
  FlatList,
} from 'react-native';

interface Post {
  userId: number;
  id: number;
  title: string;
  body: string;
}

const HomeScreen = () => {
  const [posts, setPosts] = useState<Post[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/posts');
        const data: Post[] = await response.json();
        setPosts(data);
        console.log('Posts:', data);
      } catch (error) {
        console.error('Veri çekme hatası:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchPosts();
  }, []);

  if (loading) {
    return (
      <View style={styles.center}>
        <ActivityIndicator />
        <Text>Yükleniyor...</Text>
      </View>
    );
  }

  return (
    <View style={styles.container}>
      <FlatList
        data={posts}
        keyExtractor={(item) => item.id.toString()}
        renderItem={({ item }) => (
          <View style={styles.postItem}>
            <Text style={styles.postTitle}>{item.title}</Text>
            <Text style={styles.postBody}>{item.body}</Text>
          </View>
        )}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
  },
  center: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  postItem: {
    marginBottom: 16,
  },
  postTitle: {
    fontSize: 16,
    fontWeight: 'bold',
    marginBottom: 4,
  },
  postBody: {
    fontSize: 14,
  },
});

export default HomeScreen;

<img width="1470" height="956" alt="LOGİN EKRANI" src="https://github.com/user-attachments/assets/6b1b33b3-213a-4538-a67c-e50e32acc340" />

<img width="1470" height="956" alt="REGİSTER EKRANI" src="https://github.com/user-attachments/assets/f6d35687-32aa-4b85-ba6d-39c22f4b15f7" />

<img width="1470" height="956" alt="ŞİFRELER UYUŞMUYOR" src="https://github.com/user-attachments/assets/c172df94-0aa7-43b8-80da-e54538723521" />

<img width="1470" height="956" alt="Ekran Resmi 2025-12-05 01 26 45" src="https://github.com/user-attachments/assets/5d53e672-1656-433c-ae21-91fd087a504e" />





