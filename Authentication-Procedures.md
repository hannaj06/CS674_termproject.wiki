```sql

CREATE OR REPLACE FUNCTION invalid_auth(user_name varchar) RETURNS integer AS $$
DECLARE 
	count integer;
BEGIN
	UPDATE security_services SET invalid_attempts = invalid_attempts + 1 WHERE security_services.user_name = $1;
	SELECT invalid_attempts INTO count from security_services WHERE security_services.user_name = $1;
	RETURN count;

	EXCEPTION when others then
		
		RAISE NOTICE 'ERR';
	
END;
$$ LANGUAGE plpgsql;



CREATE OR REPLACE FUNCTION user_auth(user_name varchar, pass char(32)) RETURNS security_services AS $$
DECLARE 
	current_user security_services%rowtype;
	invalid_pass security_services%rowtype;
	invalid_attempts integer;

BEGIN
	SELECT  * INTO current_user
	FROM security_services 
	WHERE security_services.user_name = $1 AND security_services.user_pass = $2 AND locked = False;
	--no auth
	IF NOT FOUND THEN
		SELECT  * INTO invalid_pass
		FROM security_services 
		WHERE security_services.user_name = $1;

		IF FOUND THEN
			SELECT * INTO invalid_attempts FROM invalid_auth($1);
			RAISE NOTICE '% invalid attempts for %', invalid_attempts, user_name;
		END IF;
		RAISE notice 'invalid username or password!';
	END IF;
	RETURN current_user;

END;
$$ LANGUAGE plpgsql;


```