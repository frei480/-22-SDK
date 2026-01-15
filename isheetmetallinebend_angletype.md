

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalLineBend ](isheetmetallinebend.md) > [ISheetMetalLineBend - свойства ](isheetmetallinebend_props.md) AngleType - Способ задания угла - угол сгиба / дополняющий угол | Scroll [ [ [ ](isheetmetallinebend_bendcoefficient.md "К следующему разделу")](isheetmetallinebend_props.md "На уровень выше")](isheetmetallinebend_angle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetallinebend.md)

Тип данных: BOOL

Синтаксис Automation:

| AngleType = iObject.AngleType; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.AngleType = AngleType; | Установить свойство ([* ](1.md)) |
| AngleType = iObject.GetAngleType; | Получить свойство ([**](2.md)) |
| iObject.SetAngleType( AngleType ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AngleType( &AngleType ); | Получить свойство |
| --- | --- |
| iObject->put_AngleType( AngleType ); | Установить свойство |
  
Значения свойства:

| TRUE | \- угол интерпретируется как угол сгиба, |
| --- | --- |
| FALSE | \- угол интерпретируется как дополняющий угол. |
  
Примечание.

Позволяет считывать и устанавливать способ задания угла.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |