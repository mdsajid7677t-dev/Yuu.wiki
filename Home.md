# Welcome to the Yuu wiki!
import React from 'react';
import { StyleSheet, Text, View, Image, ScrollView, TouchableOpacity, Linking } from 'react-native';

export default function App() {
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>ISRO के शुरुआती रॉकेट्स की कहानी 🚀</Text>
      
      <Image 
        source={{ uri: 'https://example.com/your-photo-url.jpg' }} // Yeh link daal dena (ya local asset bana)
        style={styles.image}
      />
      
      <Text style={styles.text}>
        1963: भारत का पहला sounding rocket launch - Nike-Apache from Thumba (केरल)। 
        सब कुछ bicycle और bullock cart पर ले जाया गया!
      </Text>
      
      <Text style={styles.text}>
        1967: पहला भारतीय रॉकेट - RH-75 (Rohini series) लॉन्च। 
        दो युवा इंजीनियर्स workshop में assemble करते हुए – limited resources में बड़ा सपना!
      </Text>
      
      <TouchableOpacity 
        style={styles.button}
        onPress={() => Linking.openURL('https://www.isro.gov.in/soundingRockets.html')}
      >
        <Text style={styles.buttonText}>और जानें ISRO Sounding Rockets</Text>
      </TouchableOpacity>
      
      <Text style={styles.footer}>Made with ❤️ in Patna | Inspired by early ISRO pioneers</Text>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000', padding: 20 },
  title: { fontSize: 28, color: '#fff', textAlign: 'center', marginVertical: 20, fontWeight: 'bold' },
  image: { width: '100%', height: 300, borderRadius: 10, marginBottom: 20 },
  text: { fontSize: 18, color: '#ddd', marginBottom: 15, lineHeight: 28 },
  button: { backgroundColor: '#ff6600', padding: 15, borderRadius: 10, alignItems: 'center', marginVertical: 20 },
  buttonText: { color: '#fff', fontSize: 18, fontWeight: 'bold' },
  footer: { fontSize: 14, color: '#aaa', textAlign: 'center', marginTop: 30 },
});