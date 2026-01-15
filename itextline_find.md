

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextLine ](itextline.md) > [ITextLine - методы ](itextline_methods.md) Find - Найти текст, начиная с заданной позиции | Scroll [ [ [ ](itextline_inserthypertextreference.md "К следующему разделу")](itextline_methods.md "На уровень выше")](itextline_edit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextline.md)

Синтаксис Automation :

int64 Find( int64 StartPosition, BSTR SrcText, BOOL Case, BOOL WordOnly );

Синтаксис COM :

HRESULT Find( int64 StartPosition, BSTR SrcText, BOOL Case, BOOL WordOnly, int64 * Result );

Возвращаемое значение:

|  | Позиция найденного текста или -1, если текст не найден. |
| --- | --- |
  
Входные параметры:

| StartPosition | \- начальная позиция для поиска, |
| --- | --- |
| SrcText | \- искомая подстрока, |
| NewText | \- новая строка, |
| Case | \- TRUE - различать регистр, \- FALSE - поиск без учета регистра, |
| WordOnly | \- TRUE - только слово целиком, |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |