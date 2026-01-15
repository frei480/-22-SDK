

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Трехмерное тело ](ca1747705.md) > [МЦХ тела вращения или выдавливания (Интерфейсы ksMassInertiaParam, IMassInertiaParam) ](ksmassinertiaparam.md) > [IMassInertiaParam - методы ](ksmassinertiaparam_methods.md) SetBitVectorValue - Установить значение битового вектора | Scroll [ [ [ ](ksrequestinfo3d.md "К следующему разделу")](ksmassinertiaparam_methods.md "На уровень выше")](ksmassinertiaparam_getaxisx.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmassinertiaparam.md)

Синтаксис Automation:

BOOL SetBitVectorValue (long bitVector, BOOL state);

Синтаксис COM:

BOOL SetBitVectorValue (long bitVector, BOOL state);

Входные параметры:

| bitVector | \- битовый вектор, состоящий из флагов, определяющих размерность длины, размерность массы и тип тела (тело вращения или выдавливания) для расчета МЦХ, |
| --- | --- |
| state | \- состояние битового вектора: TRUE - включен, FALSE - выключен. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
[Размерности и типы тел для расчета МЦХ...](mtypes.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |