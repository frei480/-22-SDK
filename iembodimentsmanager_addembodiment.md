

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IEmbodimentsManager ](iembodimentsmanager.md) > [IEmbodimentsManager- методы ](iembodimentsmanager_methods.md) AddEmbodiment - Добавляет новое исполнение и делает его текущим | Scroll [ [ [ ](iembodimentsmanager_addmirrorembodiment.md "К следующему разделу")](iembodimentsmanager_methods.md "На уровень выше")](iembodimentsmanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iembodimentsmanager.md)

Синтаксис Automation:

BOOL AddEmbodiment( VARIANT ParentIndex, BOOL Depended, BSTR BaseMarking, BSTR EmbodimentNumber, BSTR AdditionalNumber );

Синтаксис COM:

HRESULT AddEmbodiment( VARIANT ParentIndex, BOOL Depended, BSTR BaseMarking, BSTR EmbodimentNumber, BSTR AdditionalNumber, BOOL * Result );

Входные параметры:

| ParentIndex | \- индекс родительского исполнения, |
| --- | --- |
| Marking | \- обозначение исполнения. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |