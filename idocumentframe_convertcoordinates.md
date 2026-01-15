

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) ConvertCoordinates - Преобразовать оконные координаты в координаты СК согласно ConvertCoordTypeEnum | Scroll [ [ [ ](idocumentframe_executekompascommand.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

BOOL ConvertCoordinates (ConvertCoordTypeEnum type,

long lx,

long ly,

double* x,

double* y,

double* z);

Синтаксис COM:

HRESULT ConvertCoordinates ([in]ConvertCoordTypeEnum type,

[in]long lx,

[in]long ly,

[out]double* x,

[out]double* y,

[out]double* z,

[out, retval]

VARIANT_BOOL* Result);

Входные параметры:

| lx, ly | \- координаты в экранных пикселах, |
| --- | --- |
| type | \- тип СК в которую нужно преобразовать оконные координаты. |
  
Выходные параметры:

| x, y, z | \- координаты в мм в СК согласно [ConvertCoordTypeEnum](convertcoordtypeenum.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- преобразование прошло успешно, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Получив координаты мыши в оконных координатах при обработке событий из ksDocumentFrameNotify:

| frMouseDown | 3 | Нажатие кнопки мыши. |
| --- | --- | --- |
| frMouseUp | 4 | Отпускание кнопки мыши. |
| frMouseDblClick | 5 | Двойной щелчок мыши. |
| frMouseMove | 12 | Перемещение мыши. |
  
их можно преобразовать в системы координат, указанные в [ConvertCoordTypeEnum](convertcoordtypeenum.md):

•для графических документов можно получить координаты в СК листа и текущего вида,

•для СП и текстового документа в СК первого листа,

•для модели в СК документа и в СК текущей плоской грани. Грань должна быть выделена в дереве.

2\. Если курсор находится в нерабочей области окна активного документа, то конвертация координат не производится, возвращается FALSE. Нерабочей областью окна является, например, панель команд или панель свойств в этом же активном документе.

См. также [ConvertCoordTypeEnum](convertcoordtypeenum.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |