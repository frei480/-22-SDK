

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Параметры ](bb2370796.md) > [Интерфейс IHatchParam ](ihatchparam.md) > [IHatchParam - свойства ](ihatchparam_props.md) IsSheetAngle - Угол наклона штриховки относительно листа или границ | Scroll [ [ [ ](ihatchparam_librarystylenumber.md "К следующему разделу")](ihatchparam_props.md "На уровень выше")](ihatchparam_hatchtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ihatchparam.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- обычная штриховка (угол штриховки - постоянный), |
| --- | --- |
| FALSE | \- угол штриховки относительно ее границ сохраняется при повороте границ (используется при изображении накатки на деталях). |
  
Синтаксис Automation:

| IsSheetAngle = Object.IsSheetAngle | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.IsSheetAngle = IsSheetAngle | Установить свойство ([* ](1.md)) |
| IsSheetAngle = Object.GetIsSheetAngle() | Получить свойство ([**](2.md)) |
| Object.SetIsSheetAngle( IsSheetAngle ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_IsSheetAngle( &IsSheetAngle ) | Получить свойство |
| --- | --- |
| Object.put_IsSheetAngle( IsSheetAngle ) | Установить свойство |
  
Примечание:

Свойство позволяет устанавливать и получать признак, является ли угол наклона штриховки листовым.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |