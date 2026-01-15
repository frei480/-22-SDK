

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Информация об ошибках ](ap1713366.md) > [Интерфейс IKompasError ](ikompaserror.md) > [IKompasError- свойства ](ikompaserror_props.md) Error3D - Ошибка для 3D | Scroll [ [ [ ](ikompaserror_methods.md "К следующему разделу")](ikompaserror_props.md "На уровень выше")](ikompaserror_description.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaserror.md)

Тип данных:BOOL.

Синтаксис Automation:

| Error3D = iObject.Error3D | Получить свойство ([* ](1.md)) |
| --- | --- |
| Error3D = iObject.GetError3D() | Получить свойство([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Error3D (&Error3D) | Получить свойство |
| --- | --- |
  
Значения свойства:

| TRUE | \- ошибка возникла в 3D API (перечисление [ErrorType3d](errortype3d.md)), |
| --- | --- |
| FALSE | \- ошибка из перечисления [ErrorType](errortype.md). |
  
Примечание:

Свойство доступно только для чтения. Позволяет определить, какому из двух перечислений соответствует код ошибки, полученный через свойство [Code](ikompaserror_code.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |