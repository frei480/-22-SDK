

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationObject ](iexternaltessellationobject.md) > [IExternalTessellationObject - свойства ](iexternaltessellationobject_props.md) Visible - Идентификатор объекта | Scroll [ [ [ ](iexternaltessellationobject_methods.md "К следующему разделу")](iexternaltessellationobject_props.md "На уровень выше")](iexternaltessellationobject_objectid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationobject.md)

Тип данных: BOOL

Синтаксис Automation:

| Object.Visible( frame ) = Visible | Установить свойство ([* ](1.md)) |
| --- | --- |
| Object.SetVisible( frame, Visible ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.put_Visible( frame, Visible ) | Установить свойство |
| --- | --- |
  
Входные параметры:

| frame | \- указатель на интерфейс окна документа [IDocumentFrame](idocumentframe.md). |
| --- | --- |
  
Примечание:

1\. Позволяет изменить видимость объекта в заданном окне. Если frame == NULL, то объект будет отображаться во всех окнах документа.

2\. Свойство доступно только для изменения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |