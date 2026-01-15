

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс IText ](itext.md) > [IText - методы ](itext_methods.md) Replace - Заменить подстроку текста | Scroll [ [ [ ](itext_replacestr.md "К следующему разделу")](itext_methods.md "На уровень выше")](itext_find.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itext.md)

Синтаксис Automation:

BOOL Replace( BSTR SrcText, BSTR NewText,

BOOL Case,

BOOL WordOnly,

BOOL ReplaceAll );

Синтаксис COM:

HRESULT Replace( BSTR SrcText, BSTR NewText,

BOOL Case,

BOOL WordOnly,

BOOL ReplaceAll, BOOL * Result );

Входные параметры:

| SrcText | \- искомая подстрока, |
| --- | --- |
| NewText | \- новая строка, |
| Case | \- TRUE - различать регистр, \- FALSE - поиск без учета регистра, |
| WordOnly | \- TRUE - только слово целиком, |
| ReplaceAll | \- TRUE - заменить все вхождения, \- FALSE - заменить только первое вхождение. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |