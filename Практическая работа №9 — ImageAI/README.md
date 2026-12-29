# Детекция, классификация и трекинг в ImageAI

[Открыть ноутбук в Colab](https://colab.research.google.com/github/Dearsley/image-processing/blob/main/%D0%9F%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F%20%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%20%E2%84%969%20%E2%80%94%20ImageAI/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BD%D0%B0%D1%8F%20%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%20%E2%84%963%20%E2%80%94%20ImageAI.ipynb)

В [программе курса](https://github.com/Alexandre77777/image_processing) это практическая работа №9. В исходном ноутбуке сохранён заголовок «Проектная работа №3».

## Результаты

* YOLOv3 выделила 41 объект на пяти фотографиях из COCO128.
* InceptionV3 выбрала по пять классов для каждого из пяти других снимков. Код сохраняет 25 предсказаний в `predictions.csv`.
* YOLOv3 и ByteTrack обработали пять фрагментов по 12 секунд. Видео с разметкой сохраняются в файлах `*_tracked.mp4`.
* На фото с веб-камеры YOLOv3 распознала человека и кружку. На видео два трекера CSRT сохранили номера объектов на всех 209 кадрах. При 30 кадрах/с запись длится 6,97 секунды.

Результаты съёмки встроены в вывод пункта 4.2.3.

## Повторный запуск

В Colab начните с решения [задания 1](https://colab.research.google.com/github/Dearsley/image-processing/blob/main/%D0%9F%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F%20%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%20%E2%84%969%20%E2%80%94%20ImageAI/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BD%D0%B0%D1%8F%20%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%20%E2%84%963%20%E2%80%94%20ImageAI.ipynb#scrollTo=hsX9ocnKEjrm). Оно загружает YOLOv3 и набор фотографий, определяет функции поиска и разметки объектов. Затем выполните задания 2 и 3. Примеры преподавателя в начале требуют отдельных весов RetinaNet и ResNet50.

Для [задания 4](https://colab.research.google.com/github/Dearsley/image-processing/blob/main/%D0%9F%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F%20%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%20%E2%84%969%20%E2%80%94%20ImageAI/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BD%D0%B0%D1%8F%20%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%20%E2%84%963%20%E2%80%94%20ImageAI.ipynb#scrollTo=Nc4G2KbAx2pM) нужен OpenCV с трекером CSRT (`opencv-contrib-python`). Если используете готовые файлы, поместите `photo.jpg` и `video.mp4` в рабочую папку Colab и запустите пункты 4.2.1–4.2.3 с `new_recording = False`. Пример съёмки из пункта 4.1 пропустите, он включает камеру.

Для новой записи выполните импорты и определения функций из пункта 4.1, затем установите `new_recording = True` в пункте 4.2.1. Съёмка перезапишет одноимённые файлы в среде Colab. Итоговые файлы называются `tracked_photo.jpg` и `tracked_video.mp4`.
