# 🍱 School Meal Finder (급식 알리미)

Look up a Korean school by name, choose a date and see which meals the school has listed for that day.

[Open the live demo](https://super-speculoos-9bdce8.netlify.app/)

<img src="docs/screenshots/app.png" width="390" alt="Lunch and dinner from the public NEIS menu for Seoul High School on December 18, 2026.">

*Lunch and dinner from the public NEIS menu for Seoul High School on December 18, 2026.*

[Original project screenshot](https://github.com/user-attachments/assets/d6ae09a1-27bf-40da-81a9-eba7e32ee6ad)

## ✨ Features

* Search schools by Korean name and save the selected school in the browser.
* Browse available breakfasts, lunches and dinners by date. Toggle a meal to recalculate the total calories.
* Rate today’s meals on a five-point scale. The app can use Firestore for shared voting when configured.

## 🛠️ Built With

JavaScript, Tailwind CSS, the [NEIS Open API](https://open.neis.go.kr/), localStorage and optional Firebase services.

## How it works

School names can repeat. The app takes the education office code and school code from the selected search result, then sends both codes and the date in the menu request.

## Try it

Search for `서울고등학교`, choose the school and switch between dates. On a day with two meals, turn one off and check how the total changes.

The app can show sample data if a network request fails. It removes allergy numbers from dish names. Check the school’s official menu for allergen information.

## Run locally

From the repository folder, start a local web server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with an internet connection to load the external libraries.
