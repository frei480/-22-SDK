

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ спецификация (Интерфейс ksSpcDocument) ](ksspcdocument.md) > [ksSpcDocument - методы ](ck1881939.md) > [Колонка спецификации ](ck1871091.md) > [Стиль колонки (Интерфейс ksSpcStyleColumnParam) ](ksspcstylecolumnparam.md) > [ksSpcStyleColumnParam - методы ](ksspcstylecolumnparam_methods.md) GetAdditionalParam - Получить указатель на интерфейс дополнительной информации ksRecordTypeAttrParam или ksNumberTypeAttrParam | Scroll [ [ [ ](ksspcstylecolumnparam_init.md "К следующему разделу")](ksspcstylecolumnparam_methods.md "На уровень выше")](ksspcstylecolumnparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcstylecolumnparam.md)

Синтаксис Automation:

LPDISPATCH GetAdditionalParam();

Возвращаемое значение:

|  | \- указатель на интерфейс [ksRecordTypeAttrParam](ksrecordtypeattrparam.md) или [ksNumberTypeAttrParam](ksnumbertypeattrparam.md) |
| --- | --- |
  
Примечание:

Тип возвращаемого интерфейса зависит от типа значения в колонке [ksSpcStyleColumnParam::typeVal:](ksspcstylecolumnparam_typeval.md)

| Тип значения | Интерфейс |
| --- | --- |
| SPC_RECORD | ksRecordTypeAttrParam |
| DOUBLE_ATTR_TYPE | ksNumberTypeAttrParam |
| LINT_ATTR_TYPE | ksNumberTypeAttrParam |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |