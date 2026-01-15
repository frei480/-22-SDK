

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - свойства ](ksdocument3d_properties.md) windowNeedRebuild - Свойство необходимости перерисовки окна документа | Scroll [ [ [ ](ksdocument3d_methods.md "К следующему разделу")](ksdocument3d_properties.md "На уровень выше")](ksdocument3d_treeneedrebuild.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- надо перерисовывать, |
| --- | --- |
| FALSE | \- не надо перерисовывать. |
  
Синтаксис:

| windowNeedRebuild = object.windowNeedRebuild | Получить свойство ([* ](1.md)) |
| --- | --- |
| object.windowNeedRebuild = windowNeedRebuild | Установить свойство ([* ](1.md)) |
| windowNeedRebuild = object.GetWindowNeedRebuild() | Получить свойство ([**](2.md)) |
| object.SetWindowNeedRebuild(windowNeedRebuild) | Установить свойство ([**](2.md)) |
  
Примечание:

Свойство позволяет временно отключить перерисовку окна документа.

Используется для ускорения создания, удаления или изменения группы объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |