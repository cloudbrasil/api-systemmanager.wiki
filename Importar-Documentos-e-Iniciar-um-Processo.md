```
const _ = require('lodash');
const APISystemManager = require('@docbrasil/api-systemmanager');
const FS = require('fs');
const Path = require('path');

const Random = {
    S4: function () {
        return (((1 + Math.random()) * 0x10000) | 0).toString(16).substring(1);
    },
    guid: function (separator) {
        var separator = (_.isUndefined(separator) ? "" : separator);
        return (this.S4() + this.S4() + separator + this.S4() + separator + this.S4() + separator + this.S4() + separator + this.S4() + this.S4() + this.S4());
    },
    code: function () {
        return this.S4().toUpperCase() + '-' + this.S4().toUpperCase() + '-' + this.S4().toUpperCase();
    }
};

/**
 * Classe de Timer
 */
class Timer {
    constructor(options) {
        const self = this;
        self.options = _.assign({
            precision: 3
        }, options);
        self.marks = [];
        self.start = 0;
    }

    init() {
        const self = this;
        self.start = process.hrtime();
    }

    mark(tag) {
        var self = this;
        var timer = process.hrtime(self.start);
        var elapsed = timer[1] / 1000000; // divide by a million to get nano to milli
        self.marks.push({ tag: tag, time: timer[0] + "s, " + elapsed.toFixed(self.options.precision) + " ms" });
    }

    log(message) {
        var self = this;
        var sOut = '';
        _.each(self.marks, function(mark) {
            sOut += '[ tag: ' + mark.tag + ' - ' + mark.time + ' ]';
        });
        console.log(message ? (message + ' - ' + sOut) : sOut);
    }
}

/**
 * Classe para importar Documentos
 */
class DocumentsImport {

    #userApiKey;
    #orgProcessId;
    #areaId;
    #baseUrl;
    #user;
    #docTypeId;
    #directory;
    #files = [];
    #uploadedFiles = [];
    #docType;
    #timer = null;
    #useTimer = false;
    #userLog = true;
    #api;

    /**
     * @param params
     * @param params.userApiKey {string} A chave de API de uma usuário para integração. O usuário necessita ter permissão para acessar a DocArea e o Tipo de Documento.
     * @param params.areaId {string} o _id da DocArea no Administrador
     * @param params.docTypeId {string}  o _id do Tipo do Documento no Administrador
     * @param params.orgProcessId {string}  o _id do processo de uma organização
     * @param params.baseUrl {string=https://cloudbrasil.io} (optional) A URL para o servidor
     * @param params.directory {string} O caminho completo para o diretório que contêm os documentos para serem importados
     * @param params.useTimer {boolean=false} Se usa-se o Timer para registrar os tempos de execução da importção dos documentos
     * @param params.log {boolean=true} Se usa ou não o log de cada transação e erros de execução
     *
     *  Ordem de chamada de execução para cada documento
     *  1- getSignedUrl --> obtem a URL assinada para importação do documento
     *  2- addDocument --> adiciona o documento para o sistema através da URL assinada
     *  3- add --> adiciona os dados documento que foi importado
     *
     */
    constructor(params) {
        const self = this;
        const {
            userApiKey = '',
            areaId = '',
            baseUrl = 'https://cloudbrasil.io',
            docTypeId = '',
            directory = '',
            useTimer = false,
            log = true,
            orgProcessId = ''
        } = params;
        self.#userApiKey = userApiKey;
        self.#orgProcessId = orgProcessId;
        self.#areaId = areaId;
        self.#baseUrl = baseUrl;
        self.#docTypeId = docTypeId;
        self.#directory = directory;
        self.#uploadedFiles = [];
        self.#docType;
        self.#useTimer = useTimer;
        if(useTimer) {
            self.#timer = new Timer();
        }
        self.#userLog = log;
        self.#api = new APISystemManager({ uri: self.#baseUrl });
    }

    #log(message, content) {
        const self = this;
        if(self.#userLog) {
            if(!_.isEmpty(content)) {
                console.log(message, content);
            } else {
                console.log(message);
            }
        }
    }

    /**
     * Retorna a lista de arquivios para upload
     * @return {*[]}
     */
    get files() {
        const self = this;
        return self.#files;
    }

    /**
     * Retorna o tipo de documento
     * @return {*}
     */
    get docType() {
        const self = this;
        return self.#docType;
    }

    /**
     * Retorna o id do tipo de documento
     * @return {*}
     */
    get docTypeId() {
        const self = this;
        return self.#docTypeId;
    }

    /**
     * Retorna o id da DocArea
     * @return {*}
     */
    get areaId() {
        const self = this;
        return self.#areaId;
    }

    /**
     * Retorna o usuário logado
     * @return {*}
     */
    get user() {
        const self = this;
        return self.#user;
    }

    /**
     * Gera um ID único para o documento
     * @return {string} o ID do documento
     */
    generateDocId() {
        return Random.code();
    }

    /**
     * Faz o login no sistema usando a chave de Api do usuário
     * @return {promise<boolean>} Se autenticado ou não (true|false)
     */
    async login() {
        const self = this;
        const { auth, user = {} } = await self.#api.login.apiKey(self.#userApiKey);
        self.#user = user;
        return auth;
    }

    /**
     * Faz o Logout do usuário
     * @return {promise<object>} data Se autenticado ou não (true|false)
     * @return {boolean} data.succcess Se obteve sucesso ou não (true|false)
     */
    async logout() {
        const self = this;
        return await self.#api.login.logout(self.#user.sessionId);
    }

    /**
     * Obter a URL assinada para fazer o upload do document
     * @param {string} docId O id único do documento para fazer upload. Criad usando o 'generateDocId'
     * @param {string} fileName O nome do arquivo do documento que estamos fazendo upload
     * @param {string} type O tipo mime do documento
     * @return {Promise<object|error>} doc O documento com a URL assinada
     * @return {string} doc.docId  id único do documento para fazer upload. Criad usando o 'generateDocId'
     * @return {string} doc.name  O novo nome do arquivo que estará sendo feito o upload
     * @return {string} doc.areaId  O id da DocArea (o _id do banco de dados)
     * @return {string} doc.type  O tipo mime do documento
     * @return {string} doc.signedUrl  A URL assinada
     */
    async getSignedUrl(docId, fileName, type) {
        const self = this;
        const reqOpts = {
            methodType: 'put',
            docId,
            fileName,
            docAreaId: self.#areaId,
            type,
            orgId: self.#user.orgId,
        };
        const retData = await self.#api.user.document.signedUrl(reqOpts,self.#user.sessionId);
        return _.get(retData, 'docs.0');
    }

    /**
     * Faz upload do conteúdo com a URL assinada
     * @param content: User FS.readFileSync para pegar o conteúdo do document
     * @param signedUrl: A URL assinada que veio do getSignedUrl
     * @param type: O tipo mime do documento
     * @return {Promise<object>} data
     * @return {boolean} data.success The obteve sucesso ou não true|false
     */
    async uploadContent(content, signedUrl, type) {
        const self = this;
        const reqOpts = {
            content,
            signedUrl,
            type
        };
        const success = await self.#api.user.document.uploadSignedDocument(reqOpts);
        return success;
    }

    /**
     * Adiciona os dados do documento no sistema
     * @param {object} doc: O documento retornada da getSignedUrl
     * @param {string} docId: O id único do documento para fazer upload. Criad usando o 'generateDocId'
     * @param {string} fileName: O nome do arquivo do documento que estamos fazendo upload
     * @param {number} fileSizeInBytes: O tamanho em bytes do arquivo
     * @param content: the actual content in UTF-8
     * @return {Promise<object>} O documento criado
     */
    async add(doc, docId, fileName, fileSizeInBytes, content) {
        const self = this;
        const newDoc = {
            "orgname": self.#user.organization.orgname,
            "orgId": self.#user.orgId,
            "areaId": self.#areaId,
            "docId": docId,
            "document": doc.name,
            "type": doc.type,
            "name": fileName,
            "content": doc.filename,
            "docTypeId": self.#docTypeId,
            "docTypeFields": self.#docType.fields,
            "hasPhisicalStorage": false,
            "ocrDocumentBackend": false,
            "bytes": fileSizeInBytes,
            "docTypeFieldsData": {
                extraCliente: 'Cliente',
                extraDataDoContrato: new Date(),
                extraQtePaginas: ''
            },
            "signedUrl": doc.signedUrl
        };
        const retDoc = await self.#api.user.document.add(newDoc, self.#user.sessionId);
        return retDoc;
    }

    /**
     * Obtem os dados do Tipo de Documento. Coloca na variável interna #docType
     * @return {Promise<void>}
     */
    async getDocType() {
        const self = this;
        const reqOpts = {
          id: self.#docTypeId,
          orgId: self.#user.orgId
        };
        const retDocType = await self.#api.admin.doctypes.findById(reqOpts, self.#user.sessionId);
        self.#docType = retDocType;
    }

    /**
     * Lê todos os arquivos em um diretório como base64
     * @return {*}
     */
    readAllFiles() {
        return new Promise(resolve => {
            const self = this;
            FS.readdir(self.#directory, (err, filenames) => {
                if (err) {
                    self.#log(`Error reading directory : ${self.#directory} - error: ${err.message}`);
                    return;
                }
                filenames.forEach(filename => {
                    try {
                        let path = Path.join(self.#directory, filename);
                        let content = FS.readFileSync(path, 'base64');
                        const fileSizeInBytes = FS.statSync(path).size;
                        self.#files.push({filename, content, success: false, fileSizeInBytes});
                    } catch(ex) {
                        self.#log(`Error getting file: ${filename} - error: ${ex.message}`);
                    }
                });
                resolve();
            });
        });
    }

    /**
     * Remove todos os documentos do sistema
     * @return {*}
     */
    async removeDocuments() {
        const self = this;
        const documents = _.map(self.#files, item => { return { _id: item.createdDoc._id }; });
        const reqOpts = {
            documents,
            orgId: self.#user.orgId
        };
        return await self.#api.user.document.findByIdsAndRemove(reqOpts, self.#user.sessionId);
    }

    /**
     * Faz o upload de um documento completo
     * @param {string} file Conteúdo em base64 do arquivo
     * @return {Promise<object>} Retorna o documento criado
     * @private
     */
    async _upload(file) {
        const self = this;
        const type = 'application/pdf';
        const docId = self.generateDocId();
        const signedDoc = await self.getSignedUrl(docId, file.filename, type);
        await self.uploadContent(file.content, signedDoc.signedUrl, type);
        const createdDoc = await self.add(signedDoc, docId, file.filename, file.fileSizeInBytes, file.content);
        return createdDoc;
    }

    /**
     * Faz o upload de todos os arquivos vindo de um diretório
     * @return {Promise<void>}
     */
    async uploadFiles() {
        const self = this;
        const total = self.files.length;
        if(self.#useTimer) {
            self.timer.init();
        }
        for(let i = 0; i < total; i++) {
            const file = self.files[i];
            try {
                let createdDoc = await self._upload(file);
                file.success = true;
                file.createdDoc = createdDoc;
                self.#log(`Success importing file ${file.filename} - ${i + 1}/${total}`)
            } catch(ex) {
                self.#log(`ERROR: Could not import ${file.filename} - ${ex.message}`);
            } finally {
                if(self.#useTimer) {
                    self.timer.mark(i + 1);
                }
            }
        }

        // start the process with all the files

        await self.startProcess(self.files);

        if(self.#useTimer) {
            self.timer.log(`Files Uploaded: ${total}`);
        }
    }

    /**
     * Para cada arquivo lido e documento criado, em createdDoc, será enviado
     * como payload para iniciar o processo.
     * O orgProcessId está no constructor
     * @param files
     * @return {Promise<void>}
     */
    async startProcess(files = []) {
        const self = this;
        // prepare the document data
        const selectedDocs = [];
        for(const item of files) {
            const { createdDoc } = item;
            selectedDocs.push(createdDoc);
        }

        const payload = { selectedDocs };
        const startOpts = {
            processId: self.#orgProcessId,
            orgId: self.#user.orgId,
            payload
        };
        await self.#api.process.start(startOpts, self.#user.sessionId);
    }
}

module.exports = DocumentsImport;
```