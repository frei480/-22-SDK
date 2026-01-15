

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationObject ](iexternaltessellationobject.md) > [IExternalTessellationObject - методы ](iexternaltessellationobject_methods.md) SetAdvancedColor - Установить параметры цвета объекта | Scroll [ [ [ ](iexternaltessellationobject_setedges.md "К следующему разделу")](iexternaltessellationobject_methods.md "На уровень выше")](iexternaltessellationobject_selecttextureimage.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationobject.md)

Синтаксис Automation:

BOOL SetAdvancedColor (long color,

double ambient,

double diffuse,

double specularity,

double shininess,

double transparency,

double emission);

Синтаксис COM:

HRESULT SetAdvancedColor (COLORREF color,

double ambient,

double diffuse,

double specularity,

double shininess,

double transparency,

double emission,

BOOL * result);

Входные параметры:

| color | \- цвет, |
| --- | --- |
| ambient | \- [общий свет](ambient.md), |
| diffuse | \- [диффузия](diffuse.md), |
| specularity | \- [зеркальность](specular.md), |
| shininess | \- [блеск](shininess.md), |
| transparency | \- [прозрачность](transparency.md), |
| emission | \- [излучение](emission.md). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |