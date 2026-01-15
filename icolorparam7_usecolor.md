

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Свойства цвета объекта ](bc2297422.md) > [Интерфейс IColorParam7 ](icolorparam7.md) > [IColorParam7 - свойства ](icolorparam7_props.md) UseColor - Используемый цвет | Scroll [ [ [ ](icolorparam7_methods.md "К следующему разделу")](icolorparam7_props.md "На уровень выше")](icolorparam7_transparency.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icolorparam7.md)

Тип данных: из перечисления [UseColor](usecolor.md)

Синтаксис Automation:

| UseColor = Object.UseColor | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.UseColor = UseColor | Установить свойство ([* ](1.md)) |
| UseColor = Object.GetUseColor() | Получить свойство ([**](2.md)) |
| Object.SetUseColor( UseColor ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_UseColor( &UseColor ) | Получить свойство |
| --- | --- |
| Object.put_UseColor( UseColor ) | Установить свойство |
  
Использование свойства для объектов:

Верхний компонент  
---  
useColorOur | 0 | собственный цвет  
Вставка в сборку  
useColorOur | 0 | собственный цвет  
useColorOwner | 1 | цвет сборки  
useColorSource | 2 | цвет источника  
Грань, операции, объекты детали  
useColorOur | 0 | собственный цвет  
useColorSource | 2 | цвет источника  
Операции: вырезать выдавливанием, скругление, фаска, отверстие, оболочка, сечение плоскостью, сечение эскизом, удалить грань  
useColorOur | 0 | собственный цвет  
useColorOwner | 1 | цвет сборки  
useColorSource | 2 | цвет источника  
Тело  
useColorOur | 0 | собственный цвет  
| useColorSource | 2 | цвет источника |
  
Примечание:

В случае ошибки возвращается useColorUnknown.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |