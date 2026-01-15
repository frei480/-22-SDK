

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationManager ](iexternaltessellationmanager.md) > [IExternalTessellationManager - свойства ](iexternaltessellationmanager_props.md) ObjectsVisible - Показать\скрыть объекты | Scroll [ [ [ ](iexternaltessellationmanager_tessellationobject.md "К следующему разделу")](iexternaltessellationmanager_props.md "На уровень выше")](iexternaltessellationmanager_gdiobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationmanager.md)

Тип данных: BOOL

Синтаксис Automation:

| Object.ObjectsVisible( Ids, frame ) = Visible | Установить свойство ([* ](1.md)) |
| --- | --- |
| Object.SetObjectsVisible( Ids, frame, Visible ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.put_ObjectsVisible( Ids, frame, Visible ) | Установить свойство |
| --- | --- |
  
Входные параметры:

| Ids | \- Идентификаторы объектов тип VARIANT. Можно передать один идентификатор тип VARIANT-а VT_I4 или массив SafeArray идентификаторов тип VARIANT-а VT_ARRAY | VT_I4 |
| --- | --- |
| frame | \- указатель на интерфейс окна документа [IDocumentFrame](idocumentframe.md). |
  
Примечание:

1\. Позволяет изменить видимость объектов в заданном окне. Если frame == NULL, то объект будет отображаться во всех окнах документа.

2\. Свойство доступно только для изменения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |