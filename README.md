# 🧩 Vanilla JS Mini Projects Collection

A collection of small but practical projects written in **pure JavaScript (no frameworks)**.  
Each project demonstrates different core web concepts — from DOM manipulation and validation to Canvas drawing, storage APIs, and even Google Maps integration.

---

## 📚 Table of Contents

1. [💬 Comments App](#-comments-app)  
2. [🗂️ Drag-n-Drop](#-drag-n-drop)  
3. [🎨 Paint](#-paint)  
4. [⏱️ Task Tracker](#️-task-tracker)  
5. [🧠 Tile Game](#-tile-game)  
6. [🗺️ Travel Gid](#-travel-gid)

---

### 💬 Comments App
A simple comment submission app built with **vanilla JavaScript**, **HTML**, and **CSS**.  
Users can enter a nickname, name, and comment through a validated form — each field is checked in real-time for valid input (letters, numbers, punctuation).  
Once submitted, comments are dynamically added to the page with a timestamp, displayed instantly without reloading.

**Technologies:**  
- HTML5  
- CSS3 (basic layout & form styles)  
- JavaScript (DOM manipulation, form validation, dynamic rendering)

**Key Features:**  
- Real-time input validation with regex  
- Dynamic comment rendering without page reload  
- Auto-disable submit button until all fields are valid  
- Timestamp added to each comment

---

### 🗂️ Drag-n-Drop
> 🕹️ **[Live Demo](https://nesterenkoyevhen.github.io/dragndrop/)**

A practice project built with **pure JavaScript** to learn native drag-and-drop mechanics.  
The app allows users to **drag files into a drop zone**, generate dynamic thumbnails (for images, text, and Excel files), and rearrange uploaded items visually.  
It also supports deleting thumbnails and provides instant visual feedback during drag events.

**Technologies:**  
- HTML5  
- CSS3 (custom drag/drop styling and thumbnails)  
- JavaScript (native drag events, DOM manipulation, File API, dynamic rendering)

**Key Features:**  
- Native drag-and-drop handling without external libraries  
- Dynamic file previews with icons or background images  
- Visual drag states (`dragging`, `over`, etc.) for intuitive UX  
- Support for text, image, and Excel file types  
- Ability to remove or reorder files directly on the page

---

### 🎨 Paint
> 🎨 **[Live Demo](https://nesterenkoyevhen.github.io/paint/)**

A browser-based paint application built entirely with **vanilla JavaScript** and the **HTML5 Canvas API**.  
This project replicates basic paint functionality — users can draw with various instruments, select colors, change brush thickness, fill shapes, erase, and save their drawings as PNG images.

**Technologies:**  
- HTML5 Canvas API  
- CSS3 (layout & UI controls)  
- JavaScript (event handling, shape rendering, dynamic drawing)

**Key Features:**  
- Multiple drawing tools: Pencil, Line, Circle, Rectangle, Triangle, Star, Cloud, and Eraser  
- Customizable brush color and thickness  
- Fill or stroke options for all shapes  
- Responsive canvas resizing based on screen width  
- Clear canvas and save drawing to `.png` file  
- Real-time drawing with stored shape history (each figure persists on redraw)

---

### ⏱️ Task Tracker
> ⏱️ **[Live Demo](https://nesterenkoyevhen.github.io/tasktracker/)**

A lightweight task tracker built with **pure JavaScript**, demonstrating practical use of **LocalStorage** and **SessionStorage**.  
Users can create, pause, resume, and delete timed tasks — each task automatically tracks its duration in real time.  
Data persists across page reloads and even synchronizes between multiple browser tabs via the `storage` event.

**Technologies:**  
- HTML5  
- CSS3 (layout & visual indicators for task states)  
- JavaScript (LocalStorage, SessionStorage, Date API, DOM manipulation, timers)

**Key Features:**  
- Task creation with real-time stopwatch  
- Pause, resume, and delete functionality for each task  
- Persistent data storage using LocalStorage  
- Multi-tab synchronization via the `window.onstorage` event  
- Visual feedback for active vs. paused tasks  
- Automatic state restoration on page reload

---

### 🧠 Tile Game
A simple **memory matching game** built with **vanilla JavaScript**, **HTML**, and **CSS**.  
Players enter their nickname, then flip cards to find matching animal pairs.  
The game tracks moves, points, combo streaks, and total completion time — all displayed in a final results modal.

**Technologies:**  
- HTML5  
- CSS3 (animations, card styles, transitions)  
- JavaScript (DOM manipulation, events, timing, state tracking)

**Key Features:**  
- Interactive memory game with 8 unique animal pairs  
- Randomized tile layout on each playthrough  
- Real-time statistics: moves, points, combos, and elapsed time  
- Combo multiplier system for consecutive matches  
- Game-over modal with performance summary  
- Simple shuffle logic and fully dynamic DOM updates

---

### 🗺️ Travel Gid
A location-based travel guide built with **vanilla JavaScript**, **Fetch API**, and **Google Maps API**.  
Users can select a type of place (restaurants, museums, cafes, etc.) and a search radius — the app retrieves nearby locations based on their current geolocation and displays them on an interactive Google Map.

**Technologies:**  
- HTML5  
- CSS3 (responsive form & layout)  
- JavaScript (ES6, Fetch API, Geolocation API, Google Maps API integration)

**Key Features:**  
- Automatic user geolocation detection  
- Integration with a custom backend for CSV/JSON responses  
- Real-time data fetching and rendering on Google Maps  
- Selectable place types (Restaurant, Museum, Hotel, etc.)  
- Adjustable search radius  
- Option to export search results as `.csv`  
- Custom reusable HTTP module with async/await and multiple request types

---

## 🧑‍💻 Author
**Nesterenko Yevhen**  
Frontend Developer • [GitHub Profile](https://github.com/NesterenkoYevhen)
