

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IDrawingObject1 ](idrawingobject1.md) > [IDrawingObject1 - свойства ](idrawingobject1_props.md) AutoTransparentBackground - Включение/отключение управления очисткой фона под объектом через настройку документа | Scroll [ [ [ ](idrawingobject1_constraints.md "К следующему разделу")](idrawingobject1_props.md "На уровень выше")](idrawingobject1_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingobject1.md)

Тип данных: BOOL

Синтаксис Automation:

| AutoTransparentBackground = Object.AutoTransparentBackground | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.AutoTransparentBackground = AutoTransparentBackground | Установить свойство ([* ](1.md)) |
| AutoTransparentBackground = Object.GetAutoTransparentBackground() | Получить свойство ([**](2.md)) |
| Object.SetAutoTransparentBackground( AutoTransparentBackground ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_AutoTransparentBackground( &AutoTransparentBackground ) | Получить свойство |
| --- | --- |
| Object.put_AutoTransparentBackground( AutoTransparentBackground ) | Установить свойство |
  
Значение свойства:

| TRUE | \- включено управление очисткой фона через настройку документа, |
| --- | --- |
| FALSE | \- отключено управление очисткой фона через настройку документа. |
  
Примечание:

Позволяет включить/отключить признак подчинения очистки фона под аннотационными объектами [DrawingObject1::TransparentBackground](idrawingobject1_transparentbackground.md) настройкам документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |