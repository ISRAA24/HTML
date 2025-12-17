# HTML Summary

---

### What is HTML?

* HTML stands for **Hyper Text Markup Language**.
* It describes the **structure of a web page**.
* HTML consists of a series of **elements (tags)**.

### Why HTML?

* To understand how the **frontend works**.
* To build and test **APIs easily**.
* To debug issues between **frontend & backend**.

---

### HTML Elements & Basic Structure

* HTML element = **start tag + content + end tag**.
* Some elements have **no closing tag** like `<br>`, `<img>`.

#### Basic HTML Structure

```html
<!DOCTYPE html>
<html>
  <head></head>
  <body></body>
</html>
```

* `<!DOCTYPE html>` → Defines HTML5 document
* `<html>` → Root element
* `<head>` → Metadata container
* `<body>` → Visible page content

---

### Head Tag

* Contains **metadata** about the document.

#### Common Head Elements

* `<title>` → Page title
* `<meta>` → Character set, description, keywords, author, viewport

---

### Text & Content Elements

* **Headings:** `<h1>` to `<h6>`
* **Paragraph:** `<p>` (starts on a new line)

---

### Media Elements

* `<img>` → Images
* `<audio>` → Audio files
* `<video>` → Video files

---

### Lists

#### Types of Lists

* **Unordered List:** `<ul>` → `<li>`
* **Ordered List:** `<ol>` → `<li>`
* **Description List:** `<dl>` → `<dt>` + `<dd>`

---

### Tables

* `<table>` → Table container
* `<tr>` → Table row
* `<td>` → Table cell
* `<th>` → Table header cell

---

###  Page Layout Elements

#### Non-Semantic

* `<div>` → Defines a division or section

#### Semantic Elements

* `<header>` → Introductory content
* `<main>` → Main page content
* `<footer>` → Footer section
* `<nav>` → Navigation links
* `<section>` → Section of content

Semantic elements improve **readability & SEO**.

---

###  Links & Navigation

* `<a>` → Anchor tag for hyperlinks
* `href` → Link destination
* `target` → Where to open the link

---

###  Forms

#### Form Element

* `<form>` → Container for user input

#### Common Form Elements

* `<input>`
* `<label>`
* `<select>` & `<option>`
* `<textarea>`
* `<datalist>`
* `<button>`

---

### Input Types

#### Basic Types

* `text`, `password`, `submit`, `reset`, `color`

#### Advanced Types

* `email`, `file`, `number`, `range`, `search`
* `tel`, `date`, `time`, `week`
* `radio` → Select **one** option
* `checkbox` → Select **multiple** options

---

### Input Attributes

* `readonly` → Read-only field
* `disabled` → Disabled field
* `placeholder` → Hint text
* `required` → Mandatory field

---

###  Form Attributes

* `action` → Action on submit
* `method` → HTTP method (`GET` / `POST`)

---
