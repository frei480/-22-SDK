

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextLine ](itextline.md) > [ITextLine - методы ](itextline_methods.md) ReplaceStr - Заменить текст, начиная с заданной позиции | Scroll [ [ [ ](itextstyle.md "К следующему разделу")](itextline_methods.md "На уровень выше")](itextline_inserthypertextreference.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextline.md)

Синтаксис Automation:

BOOL ReplaceStr( int64 StartPosition, BSTR SrcText, BSTR NewText, BOOL Case, BOOL WordOnly, BOOL ReplaceAll );

Синтаксис COM :

HRESULT ReplaceStr( int64 StartPosition, BSTR SrcText, BSTR NewText, BOOL Case, BOOL WordOnly, BOOL ReplaceAll, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае изменения текста, |
| --- | --- |
| FALSE | \- в случае отмены. |
  
Входные параметры:

| StartPosition | \- начальная позиция для поиска, |
| --- | --- |
| SrcText | \- искомая подстрока, |
| NewText | \- новая строка, |
| Case | \- TRUE - различать регистр, \- FALSE - поиск без учета регистра, |
| WordOnly | \- TRUE - только слово целиком, |
| ReplaceAll | \- TRUE - заменить все вхождения, \- FALSE - заменить только первое вхождение. |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |