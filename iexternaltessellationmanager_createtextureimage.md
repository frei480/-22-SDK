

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationManager ](iexternaltessellationmanager.md) > [IExternalTessellationManager - методы ](iexternaltessellationmanager_methods.md) CreateTextureImage - Создать изображение текстуры | Scroll [ [ [ ](iexternaltessellationmanager_disablemodeldrawing.md "К следующему разделу")](iexternaltessellationmanager_methods.md "На уровень выше")](iexternaltessellationmanager_clear.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationmanager.md)

Синтаксис Automation:

long CreateTextureImage ( long Width, long Heigh,

BOOL RGBA,

BOOL WrapMode,

BOOL FiltMode,

VARIANT ImageData );

Синтаксис COM:

HRESULT CreateTextureImage ( long Width, long Heigh,

BOOL RGBA,

BOOL WrapMode,

BOOL FiltMode,

VARIANT ImageData,

long * Result );

Входные параметры:

| Width, Heigh | \- Размер изображения, |
| --- | --- |
| RGBA | \- TRUE - RGBA, FALSE - RGB, |
| WrapMode | \- Режим повторения TRUE - GL_CLAMP FALSE - GL_REPEAT, |
| FiltMode | \- Режим повторения TRUE - GL_LINEAR FALSE - GL_NEAREST, |
| ImageData | Массив байтов изображения текстуры VT_ARRAY | VT_UI1. |
  
Возвращаемое значение:

|  | \- Идентификатор текстуры. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачи, |
| --- | --- |
| FALSE | \- в случае ошибки. |
  
Примечание:

Созданная текстура используется в методе [IExternalTessellationObj::SelectTextureImage](iexternaltessellationobject_selecttextureimage.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |