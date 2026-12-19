# PandaPickCube · Практика 2

Обучение политики управления манипулятором Franka Emika Panda в MuJoCo Playground с PPO (RSL-RL). Проведено пять контролируемых экспериментов в Colab на Tesla T4 с 4096 параллельными средами.

## Результаты экспериментов

| Эксперимент | Ноутбук | Финальный `mean_reward` | SR | Инференс |
|---|---|---:|---:|---|
| baseline | [train.ipynb](notebooks/train.ipynb) | 1423,02 | 10/10 | [видео](results/baseline/evaluation/model_1000/inference.mp4) · [метрики](results/baseline/evaluation/model_1000/metrics.json) |
| max_iters_500 | [train_max_iters_500.ipynb](notebooks/train_max_iters_500.ipynb) | 1334,32 | 8/10 | [видео](results/max_iters_500/evaluation/model_499/inference.mp4) · [метрики](results/max_iters_500/evaluation/model_499/metrics.json) |
| box_target_strong | [train_box_target_strong.ipynb](notebooks/train_box_target_strong.ipynb) | 1068,80 | 0/10 | [видео](results/box_target_strong/evaluation/model_1000/inference.mp4) · [метрики](results/box_target_strong/evaluation/model_1000/metrics.json) |
| qpos_strong | [train_qpos_strong.ipynb](notebooks/train_qpos_strong.ipynb) | 4538,28 | 0/10 | [видео](results/qpos_strong/evaluation/model_1000/inference.mp4) · [метрики](results/qpos_strong/evaluation/model_1000/metrics.json) |
| entropy_low | [train_entropy_low.ipynb](notebooks/train_entropy_low.ipynb) | 1292,16 | 9/10 | [видео](results/entropy_low/evaluation/model_1000/inference.mp4) · [метрики](results/entropy_low/evaluation/model_1000/metrics.json) |

SR измеряется на десяти эпизодах с одинаковыми seed 42–51. Финальный `mean_reward` извлечён из TensorBoard. Для baseline в первоначальном JSON записано значение итерации 998, а в таблице приведено окончательное значение итерации 1000.

## Отчёты

- [Сравнение четырёх заданных запусков (урок 6)](comparison_lesson_6.md) — сводная таблица, анализ гипотез и поведения.
- [Самостоятельный эксперимент (урок 7)](experiment_lesson_7.md) — гипотеза по коэффициенту энтропии, результаты и вывод.
- [Кривые средней награды](training_curves.png) и [компоненты функции награды](reward_components.png) — исходные скалярные данные TensorBoard и сглаженные кривые.

## Артефакты и воспроизведение

В [results/](results/) для каждого эксперимента доступны конфигурация обучения, консольные логи, финальный чекпоинт, метрики, CSV десяти эпизодов и MP4. Файлы событий хранятся в [results/tensorboard_logs/](results/tensorboard_logs/); эта папка позволяет открыть пять кривых одновременно.

```bash
tensorboard --logdir results/tensorboard_logs
```

Для воспроизведения обучения загрузите соответствующий ноутбук в Google Colab, выберите GPU и выполните ячейки сверху вниз. Ноутбуки сохраняют ZIP с полным набором чекпоинтов, логов и видео. Полные исходные архивы и промежуточные модели можно хранить локально, в репозиторий включены необходимые для проверки результаты и последние модели.
