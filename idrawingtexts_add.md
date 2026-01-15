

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс IDrawingTexts ](idrawingtexts.md) > [IDrawingTexts - методы ](idrawingtexts_methods.md) Add - Создать текст на чертеже и добавить его в коллекцию | Scroll [ [ [ ](idrawingtexts_addtextmark.md "К следующему разделу")](idrawingtexts_methods.md "На уровень выше")](idrawingtexts_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](idrawingtexts.md).

Синтаксис Automation:

LPDISPATCH Add;

Синтаксис COM:

HRESULT Add( [out, retval] IDrawingText** Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс текста на чертеже [IDrawingText](idrawingtext.md). |
| --- | --- |
  
Примечание:

Метод позволяет добавить текст в коллекцию. После получения нового интерфейса нужно задать параметры текста и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |