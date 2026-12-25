# NeuroLab v0.2 starter

Первая браузерная сборка Full / Both / Deep.

## Онлайн-сборка без WSL
1. Создайте пустой GitHub-репозиторий `neurolab`.
2. Загрузите содержимое архива в корень репозитория и сделайте commit в `main`.
3. Откройте Actions → Build NeuroLab → Run workflow.
4. После зелёного завершения скачайте `NeuroLab-v0.2-browser-build` в разделе Artifacts.

GitHub Actions запускает временную Ubuntu VM, устанавливает Node.js, скачивает npm-зависимости и собирает сайт. На ноутбуке не нужны WSL, Docker, Python или Node.js.

## Локальный запуск (необязательно)
Требуется Node.js 22: `npm install` затем `npm run dev`.

## Ограничения
3D-мозг и 2D-срезы пока схематические. Нет настоящего MRI/NIfTI, Brainnetome, FEM, нейронной динамики и клинического прогнозирования. Следующие этапы: настоящая геометрия мозга, Brainnetome, Niivue, граф связей, изолированные вычислительные движки.
