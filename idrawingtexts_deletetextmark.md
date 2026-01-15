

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс IDrawingTexts ](idrawingtexts.md) > [IDrawingTexts - методы ](idrawingtexts_methods.md) DeleteTextMark - Удалить текстовую метку | Scroll [ [ [ ](idrawingtexts_findtextmark.md "К следующему разделу")](idrawingtexts_methods.md "На уровень выше")](idrawingtexts_addtextmark.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](idrawingtexts.md).

Синтаксис Automation :

BOOL DeleteTextMark( IDrawingObject * Object );

Синтаксис COM :

HRESULT DeleteTextMark( IDrawingObject * Object, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Object | \- Объект, которому принадлежит текстовая метка [IDrawingObject](idrawingobject.md). |
| --- | --- |
  
Примечание

Если у объекта есть созданная текстовая метка, она будет удалена.

Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |