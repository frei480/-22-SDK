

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с параметрическими переменными и связями ](cm1746868.md) > [Функции параметризации и ограничений ](parametrization_fncts_common.md) ksParametrizeObjects - Параметризовать группу объектов | Scroll [ [ [ ](kssetdocvariablearray.md "К следующему разделу")](parametrization_fncts_common.md "На уровень выше")](ksgetobjconstraints.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksParametrizeObjects](ksdocument2d_ksparametrizeobjects.md).

Синтаксис:

int ksParametrizeObjects (reference group, IParametrizeParam* param);

Входные параметры:

| group | \- указатель на группу объектов, |
| --- | --- |
| param | \- параметры параметризации объектов. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если group = 0, параметризуется группа выделенных объектов.

2\. Допуск на совпадение точек должен лежать в диапазоне [0...10] мм.

3\. Угловой допуск должен лежать в диапазоне [0...10] градусов.

4\. Получить интерфейс параметров параметризации можно при помощи функции [ksGetParametrizationParam](ksgetparametrizationparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |