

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


| [API интерфейсов. Версия 7](applicate.md) > [Управление изображением модели](view_managment.md) > [Интерфейс IViewProjectionManager](iviewprojectionmanager.md) > [IViewProjectionManager - свойства](iviewprojectionmanager_propers.md) BaseUserOrientation - Матрица базовой ориентации модели | Scroll [ [ [ ](iviewprojectionmanager_count.md "К следующему разделу")](iviewprojectionmanager_propers.md "На уровень выше")](iviewprojectionmanager_propers.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](iviewprojectionmanager.md)

Тип данных: VARIANT

Синтаксис Automation:

| BaseUserOrientation = Object.BaseUserOrientation | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BaseUserOrientation = BaseUserOrientation | Установить свойство ([* ](1.md)) |
| BaseUserOrientation = Object.GetBaseUserOrientation() | Получить свойство ([**](2.md)) |
| Object.SetBaseUserOrientation( BaseUserOrientation ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseUserOrientation( &BaseUserOrientation ) | Получить свойство |
| --- | --- |
| Object.put_BaseUserOrientation( BaseUserOrientation ) | Установить свойство |
  
Примечание

1.Элементы матрицы возвращаются в виде одномерного массива из 16 элементов SafeAttray типа (VT_ARRAY | VT_R8).. Матрица имеет размер 4х4.

2.Метод позволяет получить матрицу, которая может использоваться для отображения вида спереди.

3.По умолчанию используется единичная матрица без смещения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |