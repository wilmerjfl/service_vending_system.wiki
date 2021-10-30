`graph TD
    A[Demanda del cliente] -->|Envía la información| B(Creación de un ticket)
    B --> C{Proceso de gestión de tickets}
    C -->| | D[Puede resolver por si mismo el inconveniente?]
    D -->| | E[Si]
    E -->| | G[Se realiza un envio con toda la información]
    D -->| | F[No]
    F -->| | H[Un agente analiza el caso]
    H -->| | I[Presenta una solución]
    I -->| | J[Es aceptada?]
    J -->| | K[Si]
    K -->| | M[Se cierra el caso]
    J -->| | L[No]
    L -->| Se devuelve el feedback al agente | H`