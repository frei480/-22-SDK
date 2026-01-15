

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Пример простейшей программы в среде VB, оформленной в виде ActiveX библиотеки КОМПАС ](simple_sample_ax.md) > [Функции ](cr154576.md) IsOnApplication7 - Получить тип версии API, используемого библиотекой | Scroll [ [ [ ](externalgetresourcemodule.md "К следующему разделу")](cr154576.md "На уровень выше")](displaylibraryname_2.md "К предыдущему разделу") |
| --- | --- |
  
VARIANT_BOOL IsOnApplication7();

Возвращаемое значение:

| TRUE | \- библиотека использует API версии 7, |
| --- | --- |
| FALSE | \- библиотека использует API версии 5. |
  
Примечание:

Необязательный метод оформления библиотеки. Позволяет задать тип интерфейса, который будет передан библиотеке в параметре kompas метода [ExternalRunCommand](externalruncommand.md) и в параметре application метода [LibInterfaceNotifyEntry](libinterfacenotifyentry.md). Если метод в библиотеке не объявлен, то считается что библиотека использует API версии 5.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |