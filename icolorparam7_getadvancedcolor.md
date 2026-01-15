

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Свойства цвета объекта ](bc2297422.md) > [Интерфейс IColorParam7 ](icolorparam7.md) > [IColorParam7 - методы ](icolorparam7_methods.md) GetAdvancedColor - Получить параметры цвета объекта | Scroll [ [ [ ](icolorparam7_setadvancedcolor.md "К следующему разделу")](icolorparam7_methods.md "На уровень выше")](icolorparam7_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icolorparam7.md)

Синтаксис Automation:

BOOL GetAdvancedColor( long* Color,

double* Ambient,

double* Diffuse,

double* Specularity,

double* Shininess,

double* Transparency,

double* Emission );

Синтаксис COM:

HRESULT GetAdvancedColor( long* Color,

double* Ambient,

double* Diffuse,

double* Specularity,

double* Shininess,

double* Transparency,

double* Emission,

BOOL * Result );

Выходные параметры:

| color | цвет, |
| --- | --- |
| ambient | [Общий свет,](ambient.md) |
| diffuse | [Диффузия,](diffuse.md) |
| specularity | [Зеркальность,](specular.md) |
| shininess | [Блеск,](shininess.md) |
| transparency | [Прозрачность,](transparency.md) |
| emission | [Излучение.](emission.md) |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Оптические свойства задаются в относительных единицах от 0..1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |