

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс IText ](itext.md) > [IText - методы ](itext_methods.md) Find - Найти текст | Scroll [ [ [ ](itext_replace.md "К следующему разделу")](itext_methods.md "На уровень выше")](itext_edit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itext.md)

Синтаксис Automation:

int64 Find( int64 StartPosition, BSTR SrcText, BOOL Case, BOOL WordOnly );

Синтаксис COM :

RESULT Find( int64 StartPosition, BSTR SrcText, BOOL Case, BOOL WordOnly, int64 * Result );

Возвращаемое значение:

|  | \- позиция найденного текста. |
| --- | --- |
  
Входные параметры:

| StartPosition | \- начальная позиция поиска текста, |
| --- | --- |
| SrcText | \- строка поиска, |
| Case | \- различать регистр, |
| WordOnly | \- только слово целиком. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |