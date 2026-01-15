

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


| [KGAX - ActiveX компонент](kgax.md) > [Интерфейсы](co1725258.md) > [Интерфейс _DKGAX ](_dkgax.md) > [Интерфейс _DKGAX - События ](_dkgaxeventscommon.md) OnKgCreateGLList - Окончание создания листа в контексте OpenGL | Scroll [ [ [ ](_dkgaxevents_onkgaddgabarit.md "К следующему разделу")](_dkgaxeventscommon.md "На уровень выше")](_dkgaxevents_onkgpaint.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис Automation:

void OnKgCreateGLList ([in]GL

Object* glObj,

[in]KDocument3DDrawMode drawMode);

Входные параметры:

| glObj | \- интерфейс функций OpenGL системы КОМПАС [GLObject](globject.md), |
| --- | --- |
| drawMode | \- тип отображения в документе. |
  
Примечание:

После завершения отрисовки документа можно отрисовать свои объекты.

Смотрите также:

[KompasObject](kompasobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |