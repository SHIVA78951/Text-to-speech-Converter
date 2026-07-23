# 🗣️ Text to Speech Converter

A simple and responsive **Text to Speech Converter** built using **HTML, CSS, and JavaScript**. This web application converts user-entered text into spoken audio using the browser's built-in **Web Speech API**, providing a fast and interactive text-to-speech experience without any external libraries.

## 🚀 Features

- Convert text into speech instantly
- Uses the browser's built-in Web Speech API
- Simple and responsive user interface
- Input validation for empty text
- Displays error messages for invalid input
- Dynamic button text while speech is playing
- Works on desktop and mobile browsers that support Speech Synthesis

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Web Speech API

## 📂 Project Structure

```
Text-to-Speech-Converter/
│
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    └── screenshot.png
```

## ⚙️ How It Works

1. Open the application in your browser.
2. Enter text into the text area.
3. Click the **Play Converted Sound** button.
4. The browser converts the text into speech using the Speech Synthesis API.
5. If the text area is empty, an error message is displayed.

## 📸 Screenshot

Add your project screenshot inside the **assets** folder.

```
assets/screenshot.png
```

## 💡 Key Concepts Used

- Web Speech API
- Speech Synthesis
- DOM Manipulation
- Event Handling
- Input Validation
- Responsive Web Design
- Dynamic Button State Management

## 🧠 Web Speech API

The project uses the browser's built-in Speech Synthesis API.

Example:

```javascript
const speechSynth = window.speechSynthesis;
const utterance = new SpeechSynthesisUtterance(text);
speechSynth.speak(utterance);
```

## 📌 Future Improvements

- Voice Selection
- Speech Speed Control
- Pitch Adjustment
- Volume Control
- Pause and Resume Speech
- Download Audio as MP3
- Multiple Language Support
- Dark Mode
- Character Counter
- Speech Progress Indicator

## 🎯 Learning Outcomes

This project helped me understand:

- JavaScript DOM Manipulation
- Browser Web APIs
- Event Listeners
- Speech Synthesis
- Input Validation
- Responsive UI Design
- User Experience Enhancement

## 📊 Project Highlights

- Real-time Text-to-Speech Conversion
- Lightweight and Fast
- Beginner-Friendly Project
- No External APIs Required
- Responsive Design
- Clean and Interactive Interface

## 🧪 Installation

Clone the repository

```bash
git clone https://github.com/your-username/Text-to-Speech-Converter.git
```

Open the project folder

```bash
cd Text-to-Speech-Converter
```

Run the project

Simply open **index.html** in your preferred web browser.

## 🌐 Browser Support

- Google Chrome
- Microsoft Edge
- Mozilla Firefox (Limited Support)
- Safari

> Note: Speech Synthesis support may vary depending on the browser and operating system.

## 🤝 Contribution

Contributions are welcome.

1. Fork the repository

2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

**Shiva Thapliyal**

GitHub: https://github.com/SHIVA78951

LinkedIn: https://www.linkedin.com/in/shiva-thapliyal-065025260

Email: shivathapliyal1234@gmail.com

⭐ If you found this project useful, consider giving it a Star on GitHub!
