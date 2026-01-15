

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс IText ](itext.md) > [IText - методы ](itext_methods.md) AddTextLineBefore - Добавить строку c внешними данными перед строкой с заданным индексом | Scroll [ [ [ ](itext_assign.md "К следующему разделу")](itext_methods.md "На уровень выше")](itext_addtextline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itext.md)

Синтаксис Automation:

LPDISPATCH AddTextLineBefore( ksTextLineType type,

long Index,

BSTR filename );

Синтаксис COM:

HRESULT AddTextLineBefore( ksTextLineType type,

long Index,

BSTR filename,

ITextLine ** Value );

Входные параметры:

| type | \- тип строки [ksTextLineType](kstextlinetype.md), |
| --- | --- |
| Index | \- индекс строки, |
| filename | \- имя файла - источник вставки. |
  
Возвращаемое значение:

Указатель на интерфейс [ITextLine](itextline.md) строки текста.  
---  
  
Примечание:

1\. В 2D объекте таблица [IDrawingTable](idrawingtable.md) доступна возможность вставки вертикального текста, растрового объекта и фрагмента.

2\. В текстовом документе есть возможность вставки таблицы в текст.

3\. С помощью функции AddTextLine и [AddTextLineBefore](itext_addtextlinebefore.md) можно выполнить вставку следующих объектов через API системы КОМПАС:

\- для типов:

•ksTLText - простой текст,

•ksTLVerticalText - вертикальный текст.

Параметр filename используется для передачи пути к файлу с расширениями txt, rtf и kdw. Из файла будет вставлена первая строчка текста. Если расширение не задано, то параметр filename воспринимается как обычная строка и она добавляется в текст.

•ksTLFragment - вставка фрагмента.

Параметр filename используется для передачи пути к файлу фрагмента системы КОМПАС с расширением frw.

•ksTLRaster - вставка рисунка.

Параметр filename используется для передачи пути к растровым файлам.

•ksTLTable - вставка таблицы.

Параметр filename используется для передачи пути к файлу таблицы с расширением kdw. Не реализовано, вставка таблицы будет доступна в текстовом документе.

4\. Получить и изменить параметры вставленного объекта можно с помощью свойства [ITextLine::TextLineData](itextline_textlinedata.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |