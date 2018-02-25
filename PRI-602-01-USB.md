# Siedle PRI 602-01 USB Programming interface

## Official Siedle Documentation

* http://www.siedle.de/cms_dl/deDE/atid.7555/PRI-602-01-USB-Programmierinterface-USB.html

The programming interface PRI 602-… USB connects a Windows PC via the USB port to the __Siedle In-Home bus__ and the __Siedle Vario bus__.

It is currently not know whether this product uses software licensed under the GNU General Public License.

## Hardware

* __FTDI Chip__ FTDI CDM drivers are used to access this device. Most likely it contains an FTDI Chip USB-to-serial bridge chip
* Dates back to 2006 according to http://www.siedle.de/xs_db/DOKUMENT_DB/www/Konformitaetserklaerung/P/PRI_602_Programmier_Interface_Konform_Erkl.pdf
## Software
* The ZBVG 650-... is plugged into bus line rectifier BNG 650-... .
* BPS 650-0 software can be used with the USB Programming interface to access the __Siedle In-Home-Bus__ 
* PRS 602-... software can be used with the USB Programming interface to access the __Siedle Vario-Bus__ 

(Note to manufacturer: since you are using Linux in some of your products it would be nice if you would offer your software for Linux, too and not assume everyone has Windows)

Protocols

* __Siedle In-Home-Bus__ seems to be proprietary and undocumented. Needs independent security research. (Note to the manufacturer, "security by obscurity" never works. Please document the Siedle In-Home-Bus.)
* Compatible partial implementations seem to be available, e.g., from https://www.nello.io/
* __Siedle Vario-Bus__

## Developers

* TBD