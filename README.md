# Meals App

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)

An app for browsing meal categories, viewing recipes, saving favourites, and filtering meals by dietary needs built while learning Dart & Flutter.


## Screenshots

| Categories | Meal Details | Favourites | Filters |
|:---:|:---:|:---:|:---:|
| ![Categories](screenshots/categories.png) | ![Meal Details](screenshots/meal_details.png) | ![Favourites](screenshots/favourites.png) | ![Filters](screenshots/filters.png) |

## Features

- Browse meal categories in a grid
- View meals per category with image, duration, complexity and cost
- Meal details with ingredients and steps
- Add and remove favourites
- Tab-based bottom navigation and a side drawer
- Filter meals (gluten-free, lactose-free, vegetarian, vegan)
- Filter settings stay the same after reloading

## What I Learned

New concepts I picked up while building this app:

| Concept | Used for |
|---|---|
| `GridView` | Categories screen layout |
| `InkWell` | Making category cards tappable |
| Cross-screen navigation | Moving between categories, meals and details |
| `Stack`, `Positioned`, memory/network images | Meal item cards with overlaid text |
| Tab-based navigation | Switching between Categories and Favourites |
| `Drawer` and `ListTile` | Main side menu |
| `SwitchListTile` | Filter toggles |
| `PopScope` | Returning filter data when leaving the screen |
| Fallback `??` | Default values when data is null |

## Tech

- Flutter & Dart
- State management with `setState` only

## Run It

```bash
git clone https://github.com/PhyoeThantKo/meals-app.git
cd meals-app
flutter pub get
flutter run
```
