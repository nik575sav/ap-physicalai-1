# PandaPickCube · Практика 2

Обучение политики управления манипулятором Franka Emika Panda в MuJoCo Playground с PPO (RSL-RL). Проведено пять контролируемых экспериментов в Colab на Tesla T4 с 4096 параллельными средами.

## Результаты экспериментов

| Эксперимент | Ноутбук | Финальный `mean_reward` | SR | Результаты оценки |
|---|---|---:|---:|---|
| baseline | [train.ipynb](notebooks/train.ipynb) | 1423,02 | 10/10 | [метрики](results/baseline/evaluation/model_1000/metrics.json) |
| max_iters_500 | [train_max_iters_500.ipynb](notebooks/train_max_iters_500.ipynb) | 1334,32 | 8/10 | [метрики](results/max_iters_500/evaluation/model_499/metrics.json) |
| box_target_strong | [train_box_target_strong.ipynb](notebooks/train_box_target_strong.ipynb) | 1068,80 | 0/10 | [метрики](results/box_target_strong/evaluation/model_1000/metrics.json) |
| qpos_strong | [train_qpos_strong.ipynb](notebooks/train_qpos_strong.ipynb) | 4538,28 | 0/10 | [метрики](results/qpos_strong/evaluation/model_1000/metrics.json) |
| entropy_low | [train_entropy_low.ipynb](notebooks/train_entropy_low.ipynb) | 1292,16 | 9/10 | [метрики](results/entropy_low/evaluation/model_1000/metrics.json) |

SR измеряется на десяти эпизодах с одинаковыми seed 42–51. Финальный `mean_reward` извлечён из TensorBoard. Для baseline в первоначальном JSON записано значение итерации 998, а в таблице приведено окончательное значение итерации 1000.

## Отчёты

- [Сравнение четырёх заданных запусков (урок 6)](comparison_lesson_6.md) — сводная таблица, анализ гипотез и поведения.
- [Самостоятельный эксперимент (урок 7)](experiment_lesson_7.md) — гипотеза по коэффициенту энтропии, результаты и вывод.
- [Кривые средней награды](training_curves.png) и [компоненты функции награды](reward_components.png) — исходные скалярные данные TensorBoard и сглаженные кривые.

## Результаты и воспроизведение

В [results/](results/) сохранены итоговые метрики и CSV с результатами десяти эпизодов для каждого эксперимента. Конфигурации обучения заданы в соответствующих ноутбуках.

Для воспроизведения обучения загрузите ноутбук в Google Colab, выберите GPU и выполните ячейки сверху вниз. Ноутбуки сохраняют ZIP с полным набором чекпоинтов, логов и видео. Полные архивы можно скачать из папки Google Диска, указанной ниже. Для просмотра локальных файлов событий TensorBoard используйте команду:

```bash
tensorboard --logdir results/tensorboard_logs
```

## Артефакты экспериментов

[Скачать полные архивы пяти экспериментов на Google Диске](
https://drive.google.com/drive/folders/1aDKoMOn1pCVUlAT6NgF3o1UGH-zFGv2j?usp=sharing
)

В ZIP-архивах сохранены модели, чекпоинты, файлы TensorBoard, консольные логи, видео инференса и метрики. Общий объём архивов — около 429 МБ. Для просмотра кривых после скачивания распакуйте каждый архив в отдельную подпапку и укажите общий каталог в TensorBoard.

