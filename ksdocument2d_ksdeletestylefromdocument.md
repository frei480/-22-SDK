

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Стили ](bt1730613.md) DeleteStyleFromDocument - Удалить стиль из текущего документа | Scroll [ [ [ ](ksdocument2d_ksaddstyle.md "К следующему разделу")](bt1730613.md "На уровень выше")](bt1730613.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksDeleteStyleFromDocument](ksdeletestylefromdocument.md).

Синтаксис Automation:

long ksDeleteStyleFromDocument (short type,

LPDISPATCH param,

short copy);

Входные параметры:

| type | тип стиля, |
| --- | --- |
| param | указатель на интерфейс соответствующего типа, |
| copy | \- признак используемой структуры стиля: 0 - создать вручную, 1- взять стиль из библиотеки. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

В случае, когда стиль берется из библиотеки, param - указатель на интерфейс [ksLibStyle](kslibstyle.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |