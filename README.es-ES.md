# python-secp256k1

Una implementación mínima en Python de la curva elíptica secp256k1 y firmas digitales ECDSA.  
Incluye toda la matemática de la curva, generación de claves, firma y verificación.

## Características
- Operaciones de la curva secp256k1 (suma de puntos, duplicación, multiplicación escalar)
- Generación de claves privadas/públicas
- Firma de mensajes con ECDSA (Keccak-256)
- Verificación de firmas

## Descargo de responsabilidad
Este proyecto es una simple prueba de concepto para ayudar a entender cómo funcionan secp256k1 y ECDSA.  
Para cualquier uso serio, confíe en librerías de criptografía optimizadas y debidamente probadas.

## Instalación
```bash
git clone https://github.com/0xMouiz/python-secp256k1.git
cd python-secp256k1
pip install pycryptodome
```

## Uso
```bash
python3 main.py
```

## Ejemplo de Salida
```bash
[+] Private key: 0x1393b6573adf24c61b73561768d9ea4ba1670dcc77554f25938cbca621ed7645

[+] Public key: 0475ca8eaf8393377b7026664e661f63c130db105be05dd26f4431095feeed37ea48f35d4c941730943c37f5df7402e3afbbfd6e0739c67474218f8abdcd4a4dbe

[+] Signature: (23130664403154537087452900596597043914635898182345128000144997681634561679895, 80900801433921084062591453631520598013543041876276918936230036858357811199263)

[+] Signature valid? True
```

## Cómo Funciona
1. Genera una clave privada aleatoria de 256 bits.

2. Deriva la clave pública correspondiente mediante la multiplicación escalar del punto generador `G` en la curva secp256k1.

3. Aplica el hash al mensaje de entrada con Keccak-256.

4. Produce una firma ECDSA `(r, s)`.

5. Verifica la firma utilizando la clave pública.
