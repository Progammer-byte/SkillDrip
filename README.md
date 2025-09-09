# SkillDrip
A micro-learning app where users learn a new skill in 5 minutes a day.
SkillDrip - Expo + React Native starter (single-file App)
What's included:
- Expo-compatible React Native app (App.js)
- Simple navigation (Home, Lesson, Explore, Profile)
- Local sample data for skills/lessons
- Firebase initialization placeholder (Firestore + Auth) — replace with your config
- Basic streak tracking (AsyncStorage)
- Mark-as-complete flow for lessons

Setup instructions (run in terminal):
1. Install Expo CLI (if you don't have it):
   npm install -g expo-cli
2. Create a new project and replace App.js with this file, or paste into your project:
   expo init SkillDrip
   cd SkillDrip
   (choose a blank template)
3. Install dependencies:
   npm install @react-navigation/native @react-navigation/native-stack
   npm install react-native-gesture-handler react-native-safe-area-context
   npm install firebase
   npm install @react-native-async-storage/async-storage
4. Run the app:
   expo start

Notes:
- Replace the FIREBASE_CONFIG object with your Firebase project's config.
- This is a compact starter to help you get coding fast. Add more structure/files as you grow.
*/

import React, {useEffect, useState, useRef} from 'react';
import { SafeAreaView, View, Text, TouchableOpacity, FlatList, StyleSheet, ActivityIndicator, Alert } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { initializeApp } from 'firebase/app';
import { getFirestore, doc, getDoc, setDoc } from 'firebase/firestore';

// --------------------
// Firebase placeholder (replace with your config)
// --------------------
const FIREBASE_CONFIG = {
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_AUTH_DOMAIN',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_STORAGE_BUCKET',
  messagingSenderId: 'YOUR_SENDER_ID',
  appId: 'YOUR_APP_ID',
};

let firestore = null;
try {
  const fb = initializeApp(FIREBASE_CONFIG);
  firestore = getFirestore(fb);
} catch (e) {
  // If firebase credentials are missing/invalid, we'll still run offline with local data
  console.warn('Firebase init failed (ok for dev):', e.message);
}

// --------------------
// Sample data (local)
// --------------------
const SAMPLE_SKILLS = [
  {
    id: 'coding',
    title: 'Coding Basics',
    category: 'Coding',
    lessons: [
      { id: 'c1', title: 'What is code?', content: 'Code is a set of instructions for computers.' },
      { id: 'c2', title: 'Hello World', content: 'First program: print a greeting.' },
    ],
  },
  {
    id: 'cooking',
    title: 'Quick Cooking Tips',
    category: 'Cooking',
    lessons: [
      { id: 'k1', title: 'Knife Safety', content: 'Keep fingers tucked and use a sharp knife.' },
      { id: 'k2', title: 'Seasoning Basics', content: 'Salt early, taste, adjust.' },
    ],
  },
];

// --------------------
// Utilities for streaks & progress
// --------------------
const STORAGE_KEYS = {
  STREAK: '@skilldrip_streak',
  COMPLETED: '@skilldrip_completed',
  LAST_COMPLETE_DATE: '@skilldrip_last_date',
};

function todayISO() {
  const d = new Date();
  return d.toISOString().slice(0,10); // YYYY-MM-DD
}

async function getStreak() {
  const raw = await AsyncStorage.getItem(STORAGE_KEYS.STREAK);
  return raw ? parseInt(raw,10) : 0;
}
async function setStreak(n) {
  await AsyncStorage.setItem(STORAGE_KEYS.STREAK, String(n));
}
async function getLastCompleteDate() {
  return (await AsyncStorage.getItem(STORAGE_KEYS.LAST_COMPLETE_DATE)) || null;
}
async function setLastCompleteDate(dt) {
  await AsyncStorage.setItem(STORAGE_KEYS.LAST_COMPLETE_DATE, dt);
}

async function getCompletedMap() {
  const raw = await AsyncStorage.getItem(STORAGE_KEYS.COMPLETED);
  return raw ? JSON.parse(raw) : {};
}
async function markLessonComplete(lessonId) {
  const map = await getCompletedMap();
  map[lessonId] = true;
  await AsyncStorage.setItem(STORAGE_KEYS.COMPLETED, JSON.stringify(map));
  // streak logic
  const last = await getLastCompleteDate();
  const today = todayISO();
  let streak = await getStreak();
  if (last === today) {
    // already completed today - no change
  } else if (last === new Date(Date.now() - 86400000).toISOString().slice(0,10)) {
    // yesterday -> increment
    streak++;
    await setStreak(streak);
  } else {
    // reset to 1
    streak = 1;
    await setStreak(streak);
  }
  await setLastCompleteDate(today);
  return {streak, map};
}

// --------------------
// App screens
// --------------------
const Stack = createNativeStackNavigator();

function HomeScreen({ navigation }) {
  const [loading, setLoading] = useState(false);
  const [todayLesson, setTodayLesson] = useState(null);
  const [streak, setStreakState] = useState(0);

  useEffect(() => {
    (async () => {
      setLoading(true);
      // For demo, pick first lesson of first skill as today's drip.
      const l = SAMPLE_SKILLS[0].lessons[0];
      setTodayLesson({ ...l, skillTitle: SAMPLE_SKILLS[0].title });
      const s = await getStreak();
      setStreakState(s);
      setLoading(false);
    })();
  }, []);

  if (loading) return <Centered><ActivityIndicator size="large"/></Centered>;

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.header}>Today’s Drip</Text>
      <View style={styles.card}>
        <Text style={styles.cardTitle}>{todayLesson?.title}</Text>
        <Text style={styles.cardSubtitle}>{todayLesson?.skillTitle} • 5-minute lesson</Text>
        <View style={{height:12}}/>
        <View style={styles.progressBarBackground}>
          <View style={[styles.progressBarFill, {width: `${Math.min(100, streak*10)}%`}]} />
        </View>
        <Text style={{marginTop:8}}>🔥 Streak: {streak} day{streak===1?'':'s'}</Text>
        <View style={{height:16}}/>
        <TouchableOpacity style={styles.primaryButton} onPress={() => navigation.navigate('Lesson', { lesson: todayLesson })}>
          <Text style={styles.primaryButtonText}>Start Lesson</Text>
        </TouchableOpacity>
      </View>

      <View style={{height:18}} />
      <View style={{flexDirection:'row', justifyContent:'space-between'}}>
        <TouchableOpacity style={styles.ghostButton} onPress={() => navigation.navigate('Explore')}>
          <Text>Explore Skills</Text>
        </TouchableOpacity>
        <TouchableOpacity style={styles.ghostButton} onPress={() => navigation.navigate('Profile')}>
          <Text>My Profile</Text>
        </TouchableOpacity>
      </View>
    </SafeAreaView>
  );
}

function LessonScreen({ route, navigation }) {
  const { less
