# Flask Name Card

A simple personal digital name card built with **Flask**, HTML, and CSS.

This project is based on the **Identity** template by **HTML5 UP**, adapted to run as a Flask application.

## Original Template

**Identity** by HTML5 UP  
https://html5up.net | @n33co

Free for personal and commercial use under the **CCA 3.0 License**.

> Just a fun little profile/card-style template by HTML5 UP. This project adapts the original static template into a Flask application for learning purposes.

### Credits

- **Original Template:** HTML5 UP
- **Demo Images:** Unsplash
- **Icons:** Font Awesome
- **Other Libraries:** Skel, Sass, html5shiv.js, CSS3 Pie, Respond.js

## Preview

![img_1.png](application_screenshot.png)

## Features

- Flask-powered personal website
- Responsive design
- Profile avatar and background image
- Social media icons
- Easy to customize

## Installation

```bash
git clone https://github.com/Mohammad-Riaz/flask-name-card.git
cd flask-name-card
pip install flask
python server.py
```

Open:

```
http://127.0.0.1:5000
```

## Customization

### Change Images

Replace the files inside:

```
static/images/
```

with your own images using the same filenames:

- `avatar.png` → Profile picture
- `bg.jpg` → Background image

### Edit the Text

Instead of editing the HTML manually, you can edit the webpage directly.

1. Open the website.
2. Press **F12** → **Console**.
3. Run:

```javascript
document.body.contentEditable = true
```

Now simply click and edit the text on the page.

When you're finished, copy the edited HTML and replace the contents of:

```
templates/index.html
```

with your updated version.

## Technologies

- Python
- Flask
- HTML5
- CSS3