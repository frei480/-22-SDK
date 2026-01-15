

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalCut ](isheetmetalcut.md) > [ISheetMetalCut - свойства ](isheetmetalcut_props.md) Cut - Результат операции | Scroll [ [ [ ](isheetmetalcut_cuttype.md "К следующему разделу")](isheetmetalcut_props.md "На уровень выше")](isheetmetalcut_body.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetalcut.md)

Тип данных: BOOL

Синтаксис Automation:

| Cut = iObject.Cut; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Cut = Cut; | Установить свойство ([* ](1.md)) |
| Cut = iObject.GetCut(); | Получить свойство ([**](2.md)) |
| iObject.SetCut( Cut ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Cut( &Cut ); | Получить свойство |
| --- | --- |
| iObject->put_Cut( Cut ); | Установить свойство |
  
Значения свойства:

| TRUE | \- вычитание элемента, |
| --- | --- |
| FALSE | \- пересечение элементов. |
  
Примечание.

Позволяет считывать и устанавливать результат операции.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |