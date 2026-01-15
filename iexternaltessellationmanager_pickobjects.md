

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationManager ](iexternaltessellationmanager.md) > [IExternalTessellationManager - методы ](iexternaltessellationmanager_methods.md) PickObjects - Собрать объекты по лучу | Scroll [ [ [ ](iexternaltessellationobject.md "К следующему разделу")](iexternaltessellationmanager_methods.md "На уровень выше")](iexternaltessellationmanager_deletetextureimage.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationmanager.md)

Синтаксис Automation:

BOOL PickObjects( LPDISPATCH Frame, VARIANT PickRay, BOOL Visible, VARIANT * PickedObjs, VARIANT * PickedPars );

Синтаксис COM:

HRESULT PickObjects( IDocumentFrame * Frame, VARIANT PickRay, BOOL Visible, VARIANT * PickedObjs, VARIANT * PickedPars, BOOL * Result ;

Входные параметры:

| Frame | \- Указатель на интерфейс окна документа [IDocumentFrame](idocumentframe.md), |
| --- | --- |
| PickRay | \- Параметры луча ( VT_ARRAY | VT_R8 ), массив из шести элементов (Точка начала луча и единичный вектор задающий направление луча), |
| Visible | \- Признак учета видимых объектов: TRUE - пересекать только с видимыми объектами, FALSE - со всеми объектами. |
  
Выходные параметры:

| PickedObjs | \- Идентификаторы найденных внешних объектов триангуляции (VT_ARRAY | VT_UI4), |
| --- | --- |
| PickedPars | \- Параметры луча в точке пересечения с объектами (VT_ARRAY | VT_R4). |
  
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