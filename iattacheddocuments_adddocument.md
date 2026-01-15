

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс IAttachedDocuments ](iattacheddocuments.md) > [IAttachedDocuments - методы ](iattacheddocuments_methods.md) AddDocument - Добавляет новый документ к объекту спецификации и в коллекцию | Scroll [ [ [ ](ispecificationbaseobjects.md "К следующему разделу")](iattacheddocuments_methods.md "На уровень выше")](iattacheddocuments_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattacheddocuments.md)

Синтаксис Automation:

LPDISPATCH AddDocument( BSTR Name, BOOL Transmit, BOOL FillText, BSTR

Синтаксис COM:

HRESULT AddDocument( BSTR Name, BOOL Transmit, BOOL FillText, BSTR

** Result);

Возвращаемое значение:

|  | \- указатель на интерфейс [IAttachedDocumen](iattacheddocument.md)t присоединенного документа. |
| --- | --- |
  
Входные параметры:

| Name | \- полное имя присоединяемого документа, |
| --- | --- |
| Transmit | \- передавать изменения в документ, |
| FillText | \- взять данные из документа в объект спецификации, |
| EmbodimentMarking | \- имя подключаемого исполнения. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |