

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IView1 ](iview1.md) > [IView1 - свойства ](iview1_props.md) BaseObject - Опорный объект | Scroll [ [ [ ](iview1_crossed.md "К следующему разделу")](iview1_props.md "На уровень выше")](iview1_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview1.md)

Тип данных: Указатель на интерфейс [IDrawingObject](idrawingobject.md)

Синтаксис Automation:

| BaseObject = Object.BaseObject | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BaseObject = BaseObject | Установить свойство ([* ](1.md)) |
| BaseObject = Object.GetBaseObject() | Получить свойство ([**](2.md)) |
| Object.SetBaseObject( BaseObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseObject( &BaseObject ) | Получить свойство |
| --- | --- |
| Object.put_BaseObject( BaseObject ) | Установить свойство |
  
Примечание:

В зависимости от типа ассоциативного вида нужно указать вспомогательный опорный объект.

Опорный объект требуется при создании следующих видов:

•Вид по стрелке - требуется объект стрелка взгляда.

•Выносной вид - требуется объект обозначение выносного элемента.

•Вид разреза/сечения - требуется объект линия разреза.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |