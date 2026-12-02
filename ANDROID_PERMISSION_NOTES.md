# Permissões e serviços

- CAPTURE_AUDIO_OUTPUT: Permissão protegida pelo sistema.
- MODIFY_AUDIO_SETTINGS: Altera roteamento e configurações de áudio.
- RECORD_AUDIO: Grava áudio ou habilita chamadas de voz/vídeo.
- CAMERA: Captura fotos/vídeos ou habilita câmera no WebRTC.
- CAPTURE_VIDEO_OUTPUT: Permissão protegida do sistema.
- BIND_DEVICE_ADMIN: Requer ativação explícita do usuário.
- SYSTEM_ALERT_WINDOW: Autorizar exibição sobre outros apps.
- WRITE_SETTINGS: Acesso especial às configurações.
- QUERY_ALL_PACKAGES: Visibilidade ampla; sujeita a política.
- USE_FULL_SCREEN_INTENT: Uso limitado principalmente a chamadas e alarmes.

Uma permissão declarada não é autorização concedida. Health Connect precisa da biblioteca/API Health Connect e do fluxo de autorização próprio; as permissões android.permission.health.* não são solicitadas pelo diálogo genérico desta base. Acessibilidade, VPN, leitor de notificações e administração do dispositivo exigem consentimento e implementação específica. Os componentes gerados são pontos de partida.

Tipos de serviço selecionados: mediaPlayback, mediaProjection, camera, microphone, phoneCall. Verifique elegibilidade, regras de tempo e início em segundo plano na documentação Android.
