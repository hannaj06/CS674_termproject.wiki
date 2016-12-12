```sql
CREATE OR REPLACE FUNCTION lock_user() RETURNS trigger as $lock_user$
	BEGIN
		NEW.locked := True;
		RAISE NOTICE '%', NEW;
		RETURN NEW;
	END;
$lock_user$ LANGUAGE plpgsql;

CREATE TRIGGER lock_user_trigger 
	BEFORE UPDATE OF invalid_attempts on security_services
	FOR EACH ROW	
	WHEN (NEW.invalid_attempts > 3)
	EXECUTE PROCEDURE lock_user();



CREATE OR REPLACE FUNCTION unlock_user() RETURNS trigger as $unlock_user$
	BEGIN
		NEW.locked := False;
		RAISE NOTICE '%', NEW;
		RETURN NEW;
	END;
$unlock_user$ LANGUAGE plpgsql;

CREATE TRIGGER unlock_user_trigger 
	BEFORE UPDATE OF invalid_attempts on security_services
	FOR EACH ROW	
	WHEN (NEW.invalid_attempts < 3)
	EXECUTE PROCEDURE unlock_user();




```