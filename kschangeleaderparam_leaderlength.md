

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Знак изменения (Интерфейс ksChangeLeaderParam) ](kschangeleaderparam.md) > [ksChangeLeaderParam - свойства ](kschangeleaderparam_props.md) leaderLength - Длина ответвлений | Scroll [ [ [ ](kschangeleaderparam_signheight.md "К следующему разделу")](kschangeleaderparam_props.md "На уровень выше")](kschangeleaderparam_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kschangeleaderparam.md)

Тип данных: double

Синтаксис Automation:

| leaderLength = ksChangeLeaderParam.leaderLength | Получить свойство ([* ](1.md)) |
| --- | --- |
| ksChangeLeaderParam.leaderLength = leaderLength | Установить свойство ([* ](1.md)) |
| leaderLength = ksChangeLeaderParam.GetleaderLength() | Получить свойство ([**](2.md)) |
| ksChangeLeaderParam.SetleaderLength( dirX ) | Установить свойство ([**](2.md)) |
  
Примечание:

Если leaderLength >= 0, длина всех ответвлений одинакова и равна leaderLength.

Если leaderLength < 0 - ответвление на всю длину. Длина для каждого ответвления задается координатами конца ответвления.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |