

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalLineBend ](isheetmetallinebend.md) > [ISheetMetalLineBend - свойства ](isheetmetallinebend_props.md) Faces - Массив граней (SAFEARRAY) | Scroll [ [ [ ](isheetmetallinebend_internalradius.md "К следующему разделу")](isheetmetallinebend_props.md "На уровень выше")](isheetmetallinebend_dismissalangletype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetallinebend.md)

Тип данных: VARIANT

Синтаксис Automation:

| Faces = iObject.Faces; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Faces = Faces; | Установить свойство ([* ](1.md)) |
| Faces = iObject.GetFaces; | Получить свойство ([**](2.md)) |
| iObject.SetFaces( Faces ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Faces( &Faces ); | Получить свойство |
| --- | --- |
| iObject->put_Faces( Faces ); | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать грань или массив граней, участвующих в операции Сгиб по линии. Массив граней возвращается в виде массива SAFEARRAY граней LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |