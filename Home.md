trigger.ack branch provides TRIGGER.ACK macro for usage inside trigger expressions.

It's usefull for monitoring for ex. SMART

Tested with triggers like

{hostname:smart.current_pending_sector.change()}<>0 or ({TRIGGER.VALUE}=1 and {TRIGGER.ACK}=0)

When activated it stays active (without primary activation) until it's acknowledged.

see https://support.zabbix.com/browse/ZBXNEXT-104 for more info