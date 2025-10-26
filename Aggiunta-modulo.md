-- Dichiarazione variabili
SET @PLUGIN_NAME = 'NomePlugin';
SET @PLUGIN_ICON = 'fa-icon';
SET @PLUGIN_DESCRIPTION = 'Descrizione plugin';
SET @PLUGIN_ID_CATEGORY = 1;
SET @PLUGIN_KEY = 'api-key-o-key-applicativo';
SET @PLUGIN_ID_APPLICATION = 123; -- id applicativo
SET @PLUGIN_ACTIVE = 1;           -- 1 = attivo, 0 = disattivo
SET @PLUGIN_NOTE = 'Note aggiuntive'; -- opzionale

-- Inserimento nella tabella DEV modules
INSERT INTO devs_all_modules (
    name, icon, description, id_category, apikey
) VALUES (
    @PLUGIN_NAME, @PLUGIN_ICON, @PLUGIN_DESCRIPTION, @PLUGIN_ID_CATEGORY, @PLUGIN_KEY
);

-- Recupero id del modulo appena inserito (se serve per join nel modulo/applicazione)
SET @LAST_MODULE_ID = LAST_INSERT_ID();

-- Inserimento nella tabella DEV applications_modules
INSERT INTO devs_all_applications_modules (
    id_application, id_module, active, Note
) VALUES (
    @PLUGIN_ID_APPLICATION, @LAST_MODULE_ID, @PLUGIN_ACTIVE, @PLUGIN_NOTE
);

-- Inserimento nella tabella PROD modules
INSERT INTO prod_all_modules (
    name, icon, description, id_category, apikey
) VALUES (
    @PLUGIN_NAME, @PLUGIN_ICON, @PLUGIN_DESCRIPTION, @PLUGIN_ID_CATEGORY, @PLUGIN_KEY
);

-- Recupero id del modulo appena inserito in PROD
SET @LAST_MODULE_ID_PROD = LAST_INSERT_ID();

-- Inserimento nella tabella PROD applications_modules
INSERT INTO prod_all_applications_modules (
    id_application, id_module, active, Note
) VALUES (
    @PLUGIN_ID_APPLICATION, @LAST_MODULE_ID_PROD, @PLUGIN_ACTIVE, @PLUGIN_NOTE
);
