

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ спецификация (Интерфейс ksSpcDocument) ](ksspcdocument.md) > [ksSpcDocument - методы ](ck1881939.md) ksSaveDocument - Сохранить документ | Scroll [ [ [ ](ksspcdocument_kssavedocumentex.md "К следующему разделу")](ck1881939.md "На уровень выше")](ksspcdocument_ksopendocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcdocument.md)

Аналог данного метода при использовании API экспортных функций - [SaveDocument](savedocument.md).

Синтаксис Automation:

BOOL ksSaveDocument (BSTR fileName);

Входной параметр:

| fileName | \- полное имя файла, (NULL - используется имя существующего файла из документа). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

fileName определяет имя файла при сохранении в режиме Save As...

Если и в документе имя файла NULL - взводится соответствующая ошибка.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |