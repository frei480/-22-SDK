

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksIsModuleSpecificationActive - Проверить, разрешена ли работа со спецификацией | Scroll [ [ [ ](kompasobject_kslockfilecache.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksismodule3dactive.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksIsModuleSpecificationActive](ksismodulespecificationactive.md).

Синтаксис Automation:

long ksIsModuleSpecificationActive();

Возвращаемое значение:

| 1 | \- работа со спецификацией разрешена, |
| --- | --- |
| 0 | \- работа со спецификацией запрещена. |
  
Примечание:

Если ksIsModuleSpecificationActive == FALSE, работа со спецификацией запрещена.

Для включения работы со спецификацией используйте метод [KompasObject::ksModuleSpecification](kompasobject_ksmodulespecification.md). Этот же метод позволяет отключить работу со спецификацией.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |