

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Знак изменения (Интерфейс ksChangeLeaderParam) ](kschangeleaderparam.md) > [ksChangeLeaderParam - методы ](kschangeleaderparam_methods.md) SetpPolyline - Установить указатель на интерфейс динамического массива ответвлений линии-выноски ksDynamicArray типа POLYLINE_ARR | Scroll [ [ [ ](kschangeleaderparam_setptextline.md "К следующему разделу")](kschangeleaderparam_methods.md "На уровень выше")](kschangeleaderparam_init.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kschangeleaderparam.md)

Синтаксис Automation:

BOOL SetpPolyline (LPDISPATCH pPolyline);

Входной параметр:

| pPolyline | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа TEXT_LINE_ARR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

В общем случае одно ответвление - это ломаная линия. Первый узел - базовая точка (ее в массив помещать не нужно, т.к. она общая для всех ответвлений), остальные узлы - изломы (могут отсутствовать), последний узел - конец ответвления (указывает на объект).

Смотрите также:

[ksMathPointParam](ksmathpointparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |