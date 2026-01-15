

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Стили ](bt1730613.md) ksAddStyle - Добавить в документ новый стиль | Scroll [ [ [ ](ksdocument2d_ksgetstyleparam.md "К следующему разделу")](bt1730613.md "На уровень выше")](ksdocument2d_ksdeletestylefromdocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [AddStyle](addstyle.md).

Синтаксис Automation:

long ksAddStyle (short type, LPDISPATCH param, short copy);

Входные параметры:

| type | тип стиля, |
| --- | --- |
| param | указатель на интерфейс соответствующего типа, |
| copy | \- признак создания стиля: 0 - создать вручную, 1- взять стиль из библиотеки. |
  
[Типы стилей и интерфейсы...](sttypes.md)

Возвращаемое значение:

| идентификатор стиля | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. В настоящее время метод реализован для стилей кривых, текстов и штриховок.

2\. При копировании стиля из библиотеки param - указатель на интерфейс [ksLibStyle](kslibstyle.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |