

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс коллекции проекций отображения модели (Интерфейсы ksViewProjectionCollection, IViewProjectionCollection) ](ksviewprojectioncollection.md) > [IViewProjectionCollection - методы ](ksviewprojectioncollection_methods.md) GetBaseUserOrientation - Получить текущую пользовательскую базовую ориентацию модели | Scroll [ [ [ ](ksviewprojectioncollection_getcount.md "К следующему разделу")](ksviewprojectioncollection_methods.md "На уровень выше")](ksviewprojectioncollection_getbyname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksviewprojectioncollection.md)

Синтаксис Automation:

VARIANT GetBaseUserOrientation();

Синтаксис COM:

VARIANT GetBaseUserOrientation();

Возвращаемое значение:

|  | \- массив SafeAttray типа (VT_ARRAY | VT_R8). |
| --- | --- |
  
Примечание:

1\. Элементы матрицы возвращаются в виде одномерного массива из 16 элементов. Матрица имеет размер 4х4.

2\. Метод позволяет получить матрицу, которая может использоваться для отображения вида спереди.

3\. По умолчанию используется единичная матрица без смещения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |