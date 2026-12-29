# Technical Details: Twila

## 1. Development Platform

I built Twila with **Momen**, a no-code application development platform.
Momen supplies the development environment, application interface, backend services, database functions and authentication features that Twila uses.
Twila was created using configuration and tools that are part of Momen, not by writing separate frontend and backend code.

## 2. Application Architecture
Twila is organized around four sections:
- **Home:** The main landing. Introduction to Twila.
- **Mood Tracker:** Records users mood check-ins. Lets them look back at their records over time.
- **Chat:** Gives access to Twilas AI-powered assistant.
- **Journal:** Lets users write and keep reflections.
- **Profile:** Holds the user profile interface and preferences.
   Twila uses a navigation system to link these sections.

## 3. Backend and Database
Twila relies on Momens built-in backend and database to manage its data.
The database holds structures:
- **Mood entries:** Stores mood data, such as labels, intensity, optional notes and dates.
- **Journal entries:** Stores users written reflections.
- **Conversations:** Stores chat conversation records.
- **Messages:** Stores individual messages linked to conversations.
- **Memory:** Stores data for Twilas memory features.
User records are linked to account ownership in Twila.

## 4. AI Integration
The Chat section is the conversational feature of Twila.
Twila aims to give thoughtful and context-aware replies to users everyday concerns and reflections.
The AI bot that is used by Twila utilizes the built-in AI model in Momen.
Twila is meant to help with reflection and general wellbeing, not to give diagnoses, prescribe treatments or replace professional healthcare.

## 5. Privacy and Access Control

I considered privacy while developing and testing Twila.
Twila uses ownership-based access rules for user- records.
Testing covered:
- Checking if anonymous users could see protected mood, journal, memory and conversation data.
- Testing if users could get their conversation history.
- Checking if unauthorized deletion attempts were blocked.
- Verifying that an authorized owner could delete a conversation and its messages.
- Testing mood entry creation, retrieval and deletion.

These tests confirmed that Twila respected account ownership for data operations.

## 6. Interface and Responsiveness
Twila follows a Quiet Academia-inspired design system.
Its visual palette contains:
- Cream
- Lavender
- Dusty Blue
- Sage
- Charcoal

Twila was tested on desktop and mobile preview layouts and adjustments were made to navigation, spacing and component overflow.

## 7. Testing

The following areas were tested during Twila development:


 Mood Tracker - Creating, retrieving and deleting mood entries 
 Chat - Conversation history and deletion 
 Access control-  Anonymous access restrictions and account ownership 
 Journal and Memory - Protected data access checks 
 Responsive interface - Desktop and mobile layouts 
 Editor - Error checks and component warnings 

Testing was done using the platforms Preview environment.

**Development platform:** Momen

**Project:** Twila

**Hackathon:** Cosmo Hacks 2026
