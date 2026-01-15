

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationObject ](iexternaltessellationobject.md) > [IExternalTessellationObject - методы ](iexternaltessellationobject_methods.md) SetTextureImage - Установить изображение текстуры | Scroll [ [ [ ](iexternaltessellationobject_settexturepoints.md "К следующему разделу")](iexternaltessellationobject_methods.md "На уровень выше")](iexternaltessellationobject_settessellation.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationobject.md)

Синтаксис Automation:

BOOL SetTextureImage( long Width,

long Heigh,

BOOL RGBA,

BOOL WrapMode,

BOOL FiltMode,

VARIANT ImageData );

Синтаксис COM:

HRESULT SetTextureImage( long Width,

long Heigh,

BOOL RGBA,

BOOL WrapMode,

BOOL FiltMode,

VARIANT ImageData,

BOOL * Res );

Входные параметры:

| Width, Heigh | \- размер изображения, являющегося элементом текстуры; Рекомендуется использовать изображения, значения размеров которых являются целой положительной степенью числа 2; в противном случае, объекты будут неправильно выведены на печать и конвертированы в растр, |
| --- | --- |
| RGBA | \- TRUE - RGBA, \- FALSE - RGB, |
| WrapMode | режим повторения: \- TRUE - GL_CLAMP, \- FALSE - GL_REPEAT, |
| FiltMode | режим фильтрации: \- TRUE - GL_LINEAR, \- FALSE - GL_NEAREST, |
| ImageData | \- массив байтов изображения текстуры VT_ARRAY | VT_UI1. |
  
Возвращаемое значение:

| TRUE | \- в случае удачи. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |