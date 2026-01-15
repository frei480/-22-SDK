

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) IntersectCurvCurvEx - Получить координаты точек пересечения двух кривых | Scroll [ [ [ ](intersectlinlin.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](intersectcurvcurv.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

void IntersectCurvCurv (reference p1, reference p2, int *kp, double xp, double yp, int MaxCount, int touchInclude );

Входные параметры:

| p1 | \- указатель на первую кривую, |
| --- | --- |
| p2 | \- указатель на вторую кривую, |
| MaxCount | \- максимальное число выдаваемых точек пересечений, |
| touchInclude | \- включать точки касания. |
  
Выходные параметры:

| kp | \- число пересечений, |
| --- | --- |
| xp, yp | \- координаты точки пересечения. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |