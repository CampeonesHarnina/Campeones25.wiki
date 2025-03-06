# **Resumen de Cambios en SolicitudesServiceImpl para Resolver el Error de "Múltiples Representaciones" cuando se ejecutaba el test**
## _Se corrigió el error org.springframework.dao.InvalidDataAccessApiUsageException: Multiple representations of the same entity [Usuario#2] are being merged, que ocurría en los métodos post y put de SolicitudesServiceImpl. Este problema surgía debido a la creación de múltiples instancias "detached" de las entidades relacionadas (Usuario y Anuncio) con el mismo ID al usar el mapeador (SolicitudMapper), lo que generaba conflictos al intentar fusionarlas (merge) con Hibernate._

## Cambios Importantes
Inyección de Repositorios Adicionales:
Se añadieron UsuarioRepository y AnuncioRepository como dependencias en SolicitudesServiceImpl para buscar y reutilizar las entidades existentes (Usuario y Anuncio) desde la base de datos, evitando la creación de nuevas instancias duplicadas.
Código actualizado en el constructor:

```
@Autowired
public SolicitudesServiceImpl(
        SolicitudRepository solicitudRepository,
        @Qualifier("solicitudMapperImpl") SolicitudMapper solicitudMapper,
        UsuarioRepository usuarioRepository,
        AnuncioRepository anuncioRepository) {
    this.solicitudRepository = solicitudRepository;
    this.solicitudMapper = solicitudMapper;
    this.usuarioRepository = usuarioRepository;
    this.anuncioRepository = anuncioRepository;
}
```

Modificación del Método post:
Se dejó de depender completamente de SolicitudMapper.mapToEntity para crear la entidad Solicitud. En su lugar:
Se instancia una nueva Solicitud manualmente.
Los campos simples (fechaSolicitud y contestada) se asignan desde el DTO.
Las entidades relacionadas (remitente y anuncio) se obtienen de la base de datos usando sus IDs desde el DTO, evitando duplicados.
Código ajustado:

```
@Transactional
@Override
public ResponseEntity<SolicitudDTO> post(SolicitudDTO solicitudDTO) {
    Solicitud solicitud = new Solicitud();
    solicitud.setFechaSolicitud(solicitudDTO.getFechaSolicitud());
    solicitud.setContestada(solicitudDTO.isContestada());
    Usuario remitente = usuarioRepository.findById(solicitudDTO.getRemitenteId())
            .orElseThrow(() -> new RuntimeException("Usuario no encontrado"));
    Anuncio anuncio = anuncioRepository.findById(solicitudDTO.getAnuncioId())
            .orElseThrow(() -> new RuntimeException("Anuncio no encontrado"));
    solicitud.setRemitente(remitente);
    solicitud.setAnuncio(anuncio);
    Solicitud saved = solicitudRepository.save(solicitud);
    return ResponseEntity.ok(solicitudMapper.mapToDTO(saved));
}
```

Modificación del Método put:
En lugar de crear una nueva instancia de Solicitud con el mapeador y fusionarla:
Se obtiene la Solicitud existente desde la base de datos con findById.
Se actualizan los campos simples (fechaSolicitud y contestada) desde el DTO.
Las entidades relacionadas (remitente y anuncio) se buscan en la base de datos usando sus IDs desde el DTO, asegurando que se reutilicen las instancias existentes.
Código ajustado:

```
@Transactional
@Override
public ResponseEntity<SolicitudDTO> put(SolicitudDTO solicitudDTO) {
    if (solicitudRepository.existsById(solicitudDTO.id())) {
        Solicitud solicitud = solicitudRepository.findById(solicitudDTO.id())
                .orElseThrow(() -> new RuntimeException("Solicitud no encontrada"));
        solicitud.setFechaSolicitud(solicitudDTO.getFechaSolicitud());
        solicitud.setContestada(solicitudDTO.isContestada());
        Usuario remitente = usuarioRepository.findById(solicitudDTO.getRemitenteId())
                .orElseThrow(() -> new RuntimeException("Usuario no encontrado"));
        Anuncio anuncio = anuncioRepository.findById(solicitudDTO.getAnuncioId())
                .orElseThrow(() -> new RuntimeException("Anuncio no encontrado"));
        solicitud.setRemitente(remitente);
        solicitud.setAnuncio(anuncio);
        Solicitud updated = solicitudRepository.save(solicitud);
        return ResponseEntity.ok(solicitudMapper.mapToDTO(updated));
    } else {
        return ResponseEntity.notFound().build();
    }
}
```

Ajuste del DTO y Mapeador:
Se aseguró que SolicitudDTO incluya remitenteId y anuncioId como campos para obtener los IDs de las entidades relacionadas.
Se actualizó SolicitudMapper para mapear estos IDs desde las entidades (remitente.id y anuncio.id) al DTO:
```

@Mapper(componentModel = "spring")
public interface SolicitudMapper {
    @Mapping(source = "remitente.id", target = "remitenteId")
    @Mapping(source = "anuncio.id", target = "anuncioId")
    SolicitudDTO mapToDTO(Solicitud solicitud);
    Solicitud mapToEntity(SolicitudDTO solicitudDTO);
    List<SolicitudDTO> mapToDTOList(List<Solicitud> solicitudes);
}
```