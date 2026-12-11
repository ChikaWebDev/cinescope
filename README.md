# 🎬 CineScope

CineScope is a modern movie browsing website that displays the latest films using real-time data from a secure Cloudflare Worker API. It is fast, responsive, and easy to use.

---

## 📌 Overview
CineScope fetches movie data from a Cloudflare Worker that communicates with the TMDB API. This keeps the API key hidden and secure. Users can browse movie posters, ratings, release dates, and more.

---

## ✨ Features
- Latest movies
- Movie posters
- Ratings
- Release dates
- Responsive design
- Clean and simple UI

---

## 🛠️ Technologies Used
- HTML  
- CSS  
- JavaScript  
- Cloudflare Workers  
- TMDB API (secured)

---

## 🚀 How to Use 
1. Open `index.html` in your browser  
2. The site will automatically fetch movies through the Worker API

---

## 🔧 API Setup

CineScope does **not** expose the API key in the frontend.  
Instead, the TMDB API key is stored securely inside a **Cloudflare Worker**.

### How it works
- The Cloudflare Worker receives requests from the website  
- It attaches the TMDB API key internally  
- It forwards the request to TMDB  
- The frontend only uses the Worker URL: 
https://cinescope-api.miraclechika380.workers.dev/3


## 👤 Author
Miracle Chika  
Kaduna, Nigeria
## 💰 Support / Donations
If you would like to support my work, you can donate here:



- World - Card/PayPal: 
  https://opencollective.com/cinescope

- **Crypto Wallet(BEP20/ BSC):**  
  0x7Fb7290c0b2B9127042EB042438958e30280Ef3B


