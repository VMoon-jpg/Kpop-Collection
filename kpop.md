Perfect — here’s a clean, minimal **starter project** using:

* ✅ **Go** backend (basic web server)
* ✅ **JSONL** data for photo cards
* ✅ **Tailwind CSS** for styling
* ✅ **HTML templates** to render your collection

---

## 🧱 1. Project Structure

```
kpop-pc-site/
├── main.go
├── cards.jsonl
├── templates/
│   └── index.html
├── static/
│   └── tailwind.css
```

---

## 📦 2. `cards.jsonl` – Your Photo Card Data

Each line is one card, in JSONL format:

```json
{"group": "ATEEZ", "album": "Zero : Fever Pt.2", "member": "Mingi", "copies": 2, "image": "/static/mingi-fever2.jpg", "tags": ["#ATEEZ", "#FeverPt2", "#Mingi"]}
{"group": "LE SSERAFIM", "album": "UNFORGIVEN", "member": "Eunchae", "copies": 1, "image": "/static/eunchae-unforgiven.jpg", "tags": ["#LESSERAFIM", "#UNFORGIVEN", "#Eunchae"]}
```

> 🔁 You can keep adding more lines — it's very efficient.

---

## 🧠 3. `main.go` – The Go Web Server

```go
package main

import (
    "bufio"
    "encoding/json"
    "html/template"
    "log"
    "net/http"
    "os"
)

type PhotoCard struct {
    Group  string   `json:"group"`
    Album  string   `json:"album"`
    Member string   `json:"member"`
    Copies int      `json:"copies"`
    Image  string   `json:"image"`
    Tags   []string `json:"tags"`
}

func loadCards(filename string) ([]PhotoCard, error) {
    file, err := os.Open(filename)
    if err != nil {
        return nil, err
    }
    defer file.Close()

    var cards []PhotoCard
    scanner := bufio.NewScanner(file)
    for scanner.Scan() {
        var card PhotoCard
        if err := json.Unmarshal(scanner.Bytes(), &card); err != nil {
            log.Printf("error parsing line: %v", err)
            continue
        }
        cards = append(cards, card)
    }
    return cards, scanner.Err()
}

func main() {
    tmpl := template.Must(template.ParseFiles("templates/index.html"))

    http.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.Dir("static"))))

    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        cards, err := loadCards("cards.jsonl")
        if err != nil {
            http.Error(w, "Error loading cards", 500)
            return
        }
        tmpl.Execute(w, cards)
    })

    log.Println("Server started at http://localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

## 🖼 4. `templates/index.html` – Gallery Layout (Tailwind)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>K-pop PC Collection</title>
  <link href="/static/tailwind.css" rel="stylesheet">
</head>
<body class="bg-gray-100 text-gray-800">
  <div class="container mx-auto p-6">
    <h1 class="text-3xl font-bold mb-6">📸 K-pop Photocard Collection</h1>
    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
      {{range .}}
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <img src="{{.Image}}" alt="{{.Member}}" class="w-full h-60 object-cover">
        <div class="p-4">
          <h2 class="text-xl font-semibold">{{.Member}}</h2>
          <p class="text-sm text-gray-600">{{.Group}} — {{.Album}}</p>
          <p class="text-sm mt-1">Copies: {{.Copies}}</p>
          <div class="mt-2 space-x-1">
            {{range .Tags}}
            <span class="inline-block bg-blue-100 text-blue-800 text-xs px-2 py-1 rounded">{{.}}</span>
            {{end}}
          </div>
        </div>
      </div>
      {{end}}
    </div>
  </div>
</body>
</html>
```

---

## 🎨 5. `static/tailwind.css`

Use the CDN build for simplicity.

```html
<!-- Just paste this in your HTML <head> if you're not using a build step -->
<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
```

Or if you want to compile your own Tailwind CSS later, you can, but this CDN is fine for a personal project.

---

## ▶️ 6. Run Your Site

### 1. Run the Go server:

```bash
go run main.go
```

### 2. Open in your browser:

```
http://localhost:8080
```

---

## ✅ Done!

Now you can:

* Add new PCs to `cards.jsonl`
* Drop images in the `static/` folder
* Style freely with Tailwind
* Expand with filtering later (e.g., group-by tags in JS)

---

Want to add:

* Tag filtering?
* Pagination?
* Dark mode toggle?
  Let me know and I’ll help expand it!
