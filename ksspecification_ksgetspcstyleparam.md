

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetSpcStyleParam - Получить указатель на интерфейс параметров ksSpcStyleParam или ksSpcTuningStyleParam для указанного стиля спецификации | Scroll [ [ [ ](ksspecification_ksgetspctablecolumn.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetspcsectionname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSpcStyleParam](ksgetspcstyleparam.md).

Синтаксис Automation:

long ksGetSpcStyleParam (BSTR nameLib,

long numb,

LPDISPATCH par,

long tPar);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификаций (NULL - параметры берутся у текущего документа), |
| --- | --- |
| numb | \- номер стиля спецификации в библиотеке, |
| tPar | \- тип возвращаемых параметров. |
  
Выходной параметр:

| par | \- указатель на интерфейс параметров [ksSpcStyleParam](ksspcstyleparam.md) или [ksSpcTuningStyleParam](ksspctuningstyleparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

tPar = ALLPARAM - интерфейс ksSpcStyleParam,

tPar = SPC_TUNING_PARAM - интерфейс ksSpcTuningStyleParam.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |