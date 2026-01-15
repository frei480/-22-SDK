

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


| [API экспортных функций](export_function.md) > [Функции работы с документом моделью ](doc_3d_fncts_common.md) ksGet3dDocumentFromReference - Получить указатель на документ трехмерной модели, соответствующий присланному указателю | Scroll [ [ [ ](ksgetmodellibrary.md "К следующему разделу")](doc_3d_fncts_common.md "На уровень выше")](ksget3ddocument.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksGet3dDocumentFromRef](kompasobject_ksget3ddocumentfromref.md).

Синтаксис:

LPDOCUMENT3D ksGet3dDocumentFromReference (reference doc);

Входной параметр:

| doc | \- указатель на документ. |
| --- | --- |
  
Возвращаемое значение:

| указатель на документ трехмерной модели | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- если такого документа нет. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |