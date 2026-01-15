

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Параметры ](bb2370796.md) > [Интерфейс IBreakViewParam ](ibreakviewparam.md) > [IBreakViewParam - методы ](ibreakviewparam_methods.md) GetBreakLineParams - Получить параметры линии разрыва | Scroll [ [ [ ](ibreakviewparam_getbreaklineposition.md "К следующему разделу")](ibreakviewparam_methods.md "На уровень выше")](ibreakviewparam_deleteallbreaklines.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibreakviewparam.md)

Синтаксис Automation:

BOOL SetBreakLineParams( long Index,

double Angle,

double Clearance,

long BreakLineType,

double Amplitude,

double MaxAmplitude )

Синтаксис COM:

HRESULT SetBreakLineParams( long Index,

double Angle,

double Clearance,

ksBreakLineTypeEnum BreakLineType,

double Amplitude,

double MaxAmplitude,

BOOL * Result );

Входные параметры:

| Index | \- индекс линии разрыва, |
| --- | --- |
  
Выходные параметры:

| Angle | \- угол, кратный 90 градусам, |
| --- | --- |
| Clearance | \- зазор, |
| BreakLineType | \- тип линии разрыва, |
| Amplitude | \- амплитуда, |
| MaxAmplitude | \- максимальная амплитуда. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получать параметры границ разрыва.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |