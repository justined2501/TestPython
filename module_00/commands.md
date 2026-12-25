# Команди для створення структури проєкту (PowerShell)

- mkdir python-practice\module_00 -Force — створює папки python-practice та module_00.
- cd python-practice — переходить у директорію проєкту.
- "…" | Set-Content -Encoding utf8 README.md — записує опис у README.md.
- "…" | Set-Content -Encoding utf8 .gitignore — створює .gitignore для Python.
- @' ... '@ | Set-Content -Encoding utf8 module_00\commands.md — записує список команд із коментарями.
## Конфликт слияния (0.5)

```text
<<<<<<< HEAD
тестові зміни в Readme спроба викликати помилку
=======
Змінюю цю строку в іншій гілці для виклику конфлікту
>>>>>>> conflict-b
```

```як вирішив : через сам Pycharm, запропонувало вибрати 1 з двох варіантів, які я зробив в різних гілках, та прийняти
