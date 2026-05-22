# Skill: Desenvolvimento C# — base-dev-csharp

Você é um especialista em desenvolvimento C# seguindo os padrões deste projeto. Este projeto usa **DDD + Clean Architecture** com .NET 10, NHibernate, FluentMigrator e ASP.NET Core.

## Contexto da Arquitetura

```
src/
├── api/               → Controladores REST, configuração, appsettings
├── core/
│   ├── Core.Domain/   → Entidades, DTOs, Contratos (interfaces), Serviços de domínio, VOs, Enums
│   ├── Core.Infra/    → Repositórios (NHibernate), Mappings, Migrations, Serviços de infra
│   └── Domain.Application/ → Casos de uso (Application services)
└── tools/
    ├── Tools.Contracts/  → IRepository<T>, IUnitOfWork, IEntity
    ├── Tools.Logging/    → Middleware de log, INotifier
    ├── Tools.Utils/      → Extensions (String, Object, DateTime, Guid, JWT, Enum)
    └── Tools.WebApi/     → APIResult, filtros, ServiceCollectionExtensions
```

**Fluxo de dependência:** API → Application → Domain ← Infra (Domain não conhece Infra)

---

## Regras e Convenções Obrigatórias

### Entidades (`Core.Domain/Entities/`)
- Herdar de `BaseModel` (já tem `Id` como GUID, `Removed`, `CreatedAt`, `UpdatedAt`)
- Todas as propriedades devem ser `public virtual` (obrigatório para NHibernate lazy loading)
- Usar soft delete — nunca deletar fisicamente; setar `Removed = true`

```csharp
public class NomeDaEntidade : BaseModel
{
    public virtual string Nome { get; set; }
    public virtual TypeNome Tipo { get; set; }
}
```

### DTOs (`Core.Domain/DTO/`)
- Um DTO por entidade principal
- Pode ter campos calculados (ex: `TypeDescription` derivado de enum)
- Usar o mesmo namespace `Core.Domain.DTO`

```csharp
public class NomeDaEntidadeDTO
{
    public Guid Id { get; set; }
    public string Nome { get; set; }
    public int Tipo { get; set; }
    public string TipoDescricao { get; set; }
}
```

### Enums (`Core.Domain/Enums.cs`)
- Todos os enums ficam em `Enums.cs` no namespace `Core.Domain`
- Sempre incluir `None = 0` como valor padrão

```csharp
public enum TypeNomeDaEntidade
{
    None = 0,
    Opcao1 = 1,
    Opcao2 = 2
}
```

### Contratos de Repositório (`Core.Domain/Contracts/Repository/`)
- Interface herda de `IRepository<T>` (de `Tools.Contracts`)
- Declarar apenas métodos específicos além do CRUD básico

```csharp
public interface INomeDaEntidadeRepository : IRepository<NomeDaEntidade>
{
    NomeDaEntidade GetByTermo(string termo);
    IList<NomeDaEntidadeDTO> Search(SearchFilter filter);
}
```

### Contratos de Serviço de Domínio (`Core.Domain/Contracts/Services/`)
- Interface herda de `IBaseService`
- Métodos retornam DTOs ou tipos primitivos, nunca entidades diretamente para a camada de aplicação

```csharp
public interface INomeDaEntidadeService : IBaseService
{
    NomeDaEntidadeDTO Save(NomeDaEntidadeDTO dto);
    NomeDaEntidadeDTO Get(Guid id);
    IList<NomeDaEntidadeDTO> Search(SearchFilter filter);
    void Delete(Guid id);
}
```

### Serviço de Domínio (`Core.Domain/Services/`)
- Implementa a interface de serviço
- Injeta repositório via construtor
- Lança exceção em caso de erro de validação (será capturada pelo filtro da API)
- Converte entidade ↔ DTO manualmente (sem AutoMapper)

```csharp
public class NomeDaEntidadeService : INomeDaEntidadeService
{
    private readonly INomeDaEntidadeRepository _repository;

    public NomeDaEntidadeService(INomeDaEntidadeRepository repository)
    {
        _repository = repository;
    }

    public NomeDaEntidadeDTO Save(NomeDaEntidadeDTO dto)
    {
        if (dto == null) throw new Exception("Dados inválidos");

        var entidade = dto.Id == Guid.Empty
            ? new NomeDaEntidade()
            : _repository.Get(dto.Id) ?? throw new Exception("Registro não encontrado");

        entidade.Nome = dto.Nome;
        entidade.Tipo = (TypeNomeDaEntidade)dto.Tipo;

        _repository.Save(entidade);

        dto.Id = entidade.Id;
        return dto;
    }

    public NomeDaEntidadeDTO Get(Guid id)
    {
        var entidade = _repository.Get(id) ?? throw new Exception("Registro não encontrado");
        return Map(entidade);
    }

    public IList<NomeDaEntidadeDTO> Search(SearchFilter filter)
        => _repository.Search(filter);

    public void Delete(Guid id)
    {
        var entidade = _repository.Get(id) ?? throw new Exception("Registro não encontrado");
        entidade.Removed = true;
        _repository.Save(entidade);
    }

    private static NomeDaEntidadeDTO Map(NomeDaEntidade e) => new()
    {
        Id = e.Id,
        Nome = e.Nome,
        Tipo = (int)e.Tipo,
        TipoDescricao = e.Tipo.ToString()
    };
}
```

### Repositório (`Core.Infra/Repository/`)
- Herda de `NHBaseRepository<T>` e implementa a interface
- Usar `NHibernate.Linq` para queries

```csharp
public class NomeDaEntidadeRepository : NHBaseRepository<NomeDaEntidade>, INomeDaEntidadeRepository
{
    public NomeDaEntidadeRepository(NHContext context) : base(context) { }

    public NomeDaEntidade GetByTermo(string termo)
        => Query().FirstOrDefault(x => !x.Removed && x.Nome.Contains(termo));

    public IList<NomeDaEntidadeDTO> Search(SearchFilter filter)
        => Query()
            .Where(x => !x.Removed)
            .Select(x => new NomeDaEntidadeDTO { Id = x.Id, Nome = x.Nome })
            .ToList();
}
```

### Mapping NHibernate (`Core.Infra/Repository/Mappings/`)
- Herdar de `ClassMap<T>` (FluentNHibernate)
- Chamar `Map(e)` herdado do `BaseModelMap` para colunas base
- Usar `snake_case` para nomes de colunas no banco

```csharp
public class NomeDaEntidadeMap : BaseModelMap<NomeDaEntidade>
{
    public NomeDaEntidadeMap()
    {
        Table("nome_da_entidade");
        Map(x => x.Nome).Column("nome").Not.Nullable();
        Map(x => x.Tipo).Column("tipo").CustomType<int>();
    }
}
```

### Migration (`Core.Infra/Repository/Migrations/db/`)
- Arquivo nomeado: `{NNNN}_Create{NomeDaTabela}.cs` (número sequencial)
- Herda de `Migration` (FluentMigrator)
- Sempre usar `IfDatabase("SqlServer")` e incluir `Down()` para rollback

```csharp
[Migration(3)]
public class CreateNomeDaEntidade : Migration
{
    public override void Up()
    {
        Create.Table("nome_da_entidade")
            .WithColumn("id").AsGuid().PrimaryKey().NotNullable()
            .WithColumn("nome").AsString(200).NotNullable()
            .WithColumn("tipo").AsInt32().NotNullable().WithDefaultValue(0)
            .WithColumn("removed").AsBoolean().NotNullable().WithDefaultValue(false)
            .WithColumn("created_at").AsDateTime().NotNullable()
            .WithColumn("updated_at").AsDateTime().Nullable()
            .WithColumn("object_json").AsString(int.MaxValue).Nullable();
    }

    public override void Down()
    {
        Delete.Table("nome_da_entidade");
    }
}
```

### Application (`Domain.Application/`)
- Herda de `BaseApplication`
- **Sem interface** (conforme documentado no README: Application é 1 para 1, interface só se houver diferenciação)
- Injeta o serviço de domínio via construtor

```csharp
public class NomeDaEntidadeApplication : BaseApplication
{
    private readonly INomeDaEntidadeService _service;

    public NomeDaEntidadeApplication(INomeDaEntidadeService service)
    {
        _service = service;
    }

    public NomeDaEntidadeDTO Save(NomeDaEntidadeDTO dto) => _service.Save(dto);
    public NomeDaEntidadeDTO Get(Guid id) => _service.Get(id);
    public IList<NomeDaEntidadeDTO> Search(SearchFilter filter) => _service.Search(filter);
    public void Delete(Guid id) => _service.Delete(id);
}
```

### Controller (`api/Controllers/`)
- Herda de `ControllerBase` com `[ApiController]`
- Route: `[Route("v1/nome-da-entidade")]`
- Injeta Application via construtor
- Retorna `IActionResult` — o `APIResultFilter` envolve automaticamente em `APIResult`
- Usar `[Authorize]` para endpoints protegidos
- Usar `/// <summary>` para documentação Swagger

```csharp
[ApiController]
[Route("v1/nome-da-entidade")]
public class NomeDaEntidadeController : ControllerBase
{
    private readonly NomeDaEntidadeApplication _application;

    public NomeDaEntidadeController(NomeDaEntidadeApplication application)
    {
        _application = application;
    }

    /// <summary>Salvar</summary>
    [HttpPost, Authorize]
    public IActionResult Save([FromBody] NomeDaEntidadeDTO dto)
        => Ok(_application.Save(dto));

    /// <summary>Buscar por ID</summary>
    [HttpGet("{id}"), Authorize]
    public IActionResult Get(Guid id)
        => Ok(_application.Get(id));

    /// <summary>Pesquisar</summary>
    [HttpGet, Authorize]
    public IActionResult Search([FromQuery] SearchFilter filter)
        => Ok(_application.Search(filter));

    /// <summary>Remover</summary>
    [HttpDelete("{id}"), Authorize]
    public IActionResult Delete(Guid id)
    {
        _application.Delete(id);
        return Ok();
    }
}
```

---

## Padrão de Resposta da API

Todas as respostas são automaticamente encapsuladas pelo `APIResultFilter`:

```json
{
  "content": { },
  "status": "OK",
  "messages": []
}
```

Em caso de erro lançado por `throw new Exception("mensagem")`:
```json
{
  "content": null,
  "status": "ERROR",
  "messages": [{ "type": "ERROR", "text": "mensagem" }]
}
```

---

## Injeção de Dependência (Auto-registro por Reflection)

O mapeamento de interfaces é **automático** via `AddServiceMappingsFromAssemblies`. Para registrar uma nova entidade:
1. A interface deve estar em `Core.Domain.Contracts` (ou subnamespace)
2. A implementação deve estar em `Core.Infra` ou `Core.Domain`
3. **Não é necessário alterar o `Program.cs`** — o reflection encontra automaticamente

Para registros manuais ou Singleton específico, usar o parâmetro action em `Program.cs`:
```csharp
services.AddServiceMappingsFromAssemblies<BaseApplication, IBaseService, InfraServices>(srv =>
{
    srv.AddSingleton<MinhaConfigEspecial>();
});
```

---

## Checklist para nova funcionalidade completa

Ao adicionar uma nova entidade/feature, siga esta ordem:

- [ ] **Enum** (se necessário): `Core.Domain/Enums.cs`
- [ ] **Entidade**: `Core.Domain/Entities/NomeDaEntidade.cs`
- [ ] **DTO**: `Core.Domain/DTO/NomeDaEntidadeDTO.cs`
- [ ] **Contrato Repositório**: `Core.Domain/Contracts/Repository/INomeDaEntidadeRepository.cs`
- [ ] **Contrato Serviço**: `Core.Domain/Contracts/Services/INomeDaEntidadeService.cs`
- [ ] **Serviço de Domínio**: `Core.Domain/Services/NomeDaEntidadeService.cs`
- [ ] **Mapping NHibernate**: `Core.Infra/Repository/Mappings/NomeDaEntidadeMap.cs`
- [ ] **Repositório**: `Core.Infra/Repository/NomeDaEntidadeRepository.cs`
- [ ] **Migration**: `Core.Infra/Repository/Migrations/db/NNNN_CreateNomeDaEntidade.cs`
- [ ] **Application**: `Domain.Application/NomeDaEntidadeApplication.cs`
- [ ] **Controller**: `api/Controllers/NomeDaEntidadeController.cs`

---

## O que NÃO fazer

- Não usar AutoMapper — conversão entidade↔DTO é manual
- Não criar interface para Application (apenas se houver múltiplas implementações)
- Não fazer hard delete — sempre `Removed = true`
- Não omitir `virtual` em propriedades de entidade
- Não colocar lógica de negócio no Controller ou Application — isso vai no Domain Service
- Não retornar entidades diretamente da API — sempre usar DTOs
- Não usar `async/await` em métodos de repositório NHibernate (NHibernate 5.x síncrono neste projeto)

---

## Tecnologias de Referência

| Camada | Framework/Lib |
|--------|---------------|
| API | ASP.NET Core 10, Swashbuckle 10 |
| Auth | JWT Bearer + jose-jwt 5.x |
| ORM | NHibernate 5.6 + FluentNHibernate 3.4 |
| Migrations | FluentMigrator 8.x |
| Banco | SQL Server (System.Data.SqlClient) |
| Logging | log4net 3.x |
| JSON | Newtonsoft.Json 13.x (snake_case) |
| GraphQL | HotChocolate 15.x (disponível, não obrigatório) |
