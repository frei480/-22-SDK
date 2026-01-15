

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) Интерфейс IDrawingText | Scroll [ [ [ ](idrawingtext_props.md "К следующему разделу")](bb3219840.md "На уровень выше")](idrawingtable_save.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс текста на чертеже.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IDrawingText](idrawingtext.md)

[IText](itext.md)

Примечание:

1\. Интерфейс позволяет создать текст на чертеже. В общем случае это может быть многострочный, отформатированный по высоте и горизонтали текст.

2\. У данного интерфейса можно получить дополнительный интерфейс [IText](itext.md) посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md).

3\. Интерфейс можно получить у интерфейса коллекции текстов на чертеже, используя свойство [IDrawingTexts::DrawingText](idrawingtexts_drawingtext.md).

Подразделы:

[IDrawingText - свойства ](idrawingtext_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |