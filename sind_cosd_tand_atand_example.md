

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


| » Нет разделов более высокого уровня « Пример использования тригонометрических функций | Scroll |
| --- | --- |
  
void Trig_Example (void) {

double h, b, Ang =60;

/* Построение прямоугольного треугольника с гипотенузой L и углом Ang */

h = L * SinD (Ang); /* высота треугольника */

b = L * CosD (Ang); /* основание треугольника */

LineSeg ( 0, 0, 0, h, 1);

LineSeg ( 0, h, b, 0, 1);

LineSeg ( b, 0, 0, 0, 1);

/* Связь катетов */

h = b * TanD (Ang);

/* Обратное вычисление угла */

Ang = AtanD (h / b);

}; /* Trig_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |