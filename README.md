# coffee_stukan — Кав'ярня «Зерно»

Лабораторна робота 3-5. Верстка інтерфейсу за макетом та розробка багатоекранного застосунку на Flutter (достатній рівень).

Виконав: Стукан В. В., гр. ІПЗ-42

## Реалізовано

- екран «Меню»: AppBar, блок привітання, фільтр категорій (Wrap, ChoiceChip), сітка карток (GridView), лічильник кошика (Badge);
- екран «Деталі товару»: вибір кількості (StatefulWidget, setState), додавання до кошика зі SnackBar, анімація Hero;
- екран «Кошик»: ListView.builder, видалення свайпом (Dismissible), підсумкова сума (RichText);
- тема застосунку на основі ColorScheme.fromSeed (#6D4C41);
- передавання товару на екран деталей через конструктор, Navigator.push / Navigator.pop.

## Скріншоти

**1. Результат flutter doctor** (виконано `flutter doctor -v`: розділи Flutter та Android toolchain позначені ✓; Android Studio встановлено й працює (див. скріншот 2), але ця версія Flutter не виводить для нього окремий розділ)

![flutter doctor](screenshots/01_flutter_doctor.png)

**2. Вікно Android Studio з відкритим проєктом coffee_stukan і запущеним емулятором**

![Android Studio](screenshots/02_android_studio.png)

**3. Екран «Меню»: блок «Виконав: …» з власними даними**

![Меню](screenshots/03_menu.png)

**4. Екран «Деталі товару» (Капучино)**

![Деталі товару](screenshots/04_details.png)

**5. Екран «Меню» після додавання товару: видно SnackBar і лічильник на іконці кошика**

![SnackBar і лічильник](screenshots/05_snackbar.png)

**6. Екран «Меню» з вибраним фільтром категорії «Кава»**

![Фільтр категорій](screenshots/06_filter.png)

**7. Екран «Кошик»: три різні товари, один із кількістю 2, загальна сума 255 грн**

![Кошик](screenshots/07_cart.png)

**8. Екран «Кошик» після видалення позиції свайпом: сума перерахована (125 грн)**

![Кошик після свайпу](screenshots/08_cart_swipe.png)
