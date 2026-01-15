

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IParts7 ](iparts7.md) > [IParts7 - методы ](iparts7_methods.md) Add - Создать новый компонент и добавить егов документ и коллекцию | Scroll [ [ [ ](iparts7_addfromfile.md "К следующему разделу")](iparts7_methods.md "На уровень выше")](iparts7_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparts7.md)

Синтаксис Automation:

LPDISPATCH Add( LPCTSTR FileName, LPDISPATCH plane );

Синтаксис COM:

HRESULT Add([in] BSTR FileName, [in] IModelObject * Plane, [out, retval] IPart7 ** Result);

Входные параметры:

| FileName | \- имя файла детали, создаваемой в сборке, |
| --- | --- |
| Plane | \- указатель на интерфейс плоского объекта, к которому приклеивается деталь. |
  
Возвращаемое значение:

| указатель на интерфейс [IPart7](ipart7.md) | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |