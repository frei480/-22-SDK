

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) GetPickRay - Преобразовать оконные координаты в луч взгляда | Scroll [ [ [ ](idocumentframe_getworkarearect.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_gethwnd.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

BOOL GetPickRay ( long lx, long ly,

double* x, double* y, double* z,

double* zx, double* zy, double* zz);

Синтаксис COM:

HRESULT GetPickRay( long lx, long ly,

double* x, double* y, double* z,

double* zx, double* zy, double* zz,

VARIANT_BOOL* Result);

Входные параметры:

| lx, ly | \- координаты в экранных пикселах. |
| --- | --- |
  
Выходные параметры:

| x, y, z | \- координаты точки на ближайший к лучу взгляда объект, в координатах компонента, |
| --- | --- |
| zx, zy, zz | \- направления вектора взгляда. |
  
Возвращаемое значение:

| TRUE | \- преобразование прошло успешно, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Луч смотрит перпендикулярно экрану. Луч строится с учетом перспективной проекции, если она включена.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |