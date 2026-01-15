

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс коллекции проекций отображения модели (Интерфейсы ksViewProjectionCollection, IViewProjectionCollection) ](ksviewprojectioncollection.md) > [IViewProjectionCollection - методы ](ksviewprojectioncollection_methods.md) GetByName - Получить указатель на элемент массива по имени | Scroll [ [ [ ](ksviewprojectioncollection_getbaseuserorientation.md "К следующему разделу")](ksviewprojectioncollection_methods.md "На уровень выше")](ksviewprojectioncollection_getbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksviewprojectioncollection.md)

Синтаксис Automation:

LPDISPATCH GetByName (BSTR name, BOOL testFullName, BOOL testIgnoreCase);

Синтаксис COM:

LPVIEWPROJECTION GetByName (LPOLESTR name, BOOL testFullName, BOOL testIgnoreCase);

Входные параметры:

| name | \- имя проекции, |
| --- | --- |
| testFullName | \- признак полного имени: TRUE - name - полное имя, FALSE - имя name может быть частью полного имени, |
| testIgnoreCase | \- признак игнорирования регистра символов: TRUE - игнорировать регистр, FALSE - учитывать регистр. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksViewProjection](ksviewprojection.md) или [IViewProjection](ksviewprojection.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |