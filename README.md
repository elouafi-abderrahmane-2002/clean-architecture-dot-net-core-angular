# 🧱 Clean Architecture — ASP.NET Core + Angular

La Clean Architecture de Robert C. Martin répond à une question simple :
comment organiser le code pour que les décisions de business ne dépendent
pas des détails techniques (base de données, framework, UI) ? Ce projet
l'applique sur un stack ASP.NET Core (backend) + Angular (frontend),
avec des tests unitaires qui prouvent que le découplage fonctionne réellement.

---

## Principe : la règle de dépendance

```
  ┌─────────────────────────────────────────────────────┐
  │                                                     │
  │   ┌─────────────────────────────────────────────┐  │
  │   │                                             │  │
  │   │   ┌───────────────────────────────────┐    │  │
  │   │   │                                   │    │  │
  │   │   │   ┌───────────────────────────┐   │    │  │
  │   │   │   │      ENTITIES / DOMAIN    │   │    │  │
  │   │   │   │  (règles métier pures)    │   │    │  │
  │   │   │   └───────────────────────────┘   │    │  │
  │   │   │         USE CASES                 │    │  │
  │   │   │  (orchestration business)         │    │  │
  │   │   └───────────────────────────────────┘    │  │
  │   │           INFRASTRUCTURE                   │  │
  │   │  (base de données, APIs externes)          │  │
  │   └─────────────────────────────────────────────┘  │
  │                   UI / Frameworks                  │
  │              (Angular, ASP.NET Core)               │
  └─────────────────────────────────────────────────────┘

  Règle : les dépendances ne pointent QUE vers l'intérieur.
  Le Domain ne connaît pas Entity Framework.
  L'Infrastructure ne connaît pas Angular.
```

---

## Structure du projet ASP.NET Core

```
  backend/
  ├── Domain/                    ← aucune dépendance externe
  │   ├── Entities/
  │   │   └── Product.cs
  │   ├── Interfaces/            ← contrats (pas d'implémentation)
  │   │   └── IProductRepository.cs
  │   └── Services/
  │       └── ProductDomainService.cs
  │
  ├── Application/               ← orchestration, use cases
  │   ├── Commands/
  │   │   └── CreateProductCommand.cs
  │   ├── Queries/
  │   │   └── GetProductsQuery.cs
  │   └── Handlers/
  │       └── CreateProductHandler.cs
  │
  ├── Infrastructure/            ← implémentations concrètes
  │   ├── Persistence/
  │   │   ├── AppDbContext.cs    ← Entity Framework
  │   │   └── ProductRepository.cs  ← implémente IProductRepository
  │   └── Services/
  │       └── EmailService.cs
  │
  └── API/                       ← controllers, DI config
      ├── Controllers/
      │   └── ProductsController.cs
      └── Program.cs             ← enregistrement des dépendances
```

---

## Injection de dépendances — découplage total

```csharp
// Domain/Interfaces/IProductRepository.cs
// Le Domain définit le contrat — sans savoir comment c'est implémenté
public interface IProductRepository
{
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task AddAsync(Product product);
}

// Infrastructure/Persistence/ProductRepository.cs
// L'Infrastructure implémente — dépend d'EF Core, pas du Domain
public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;

    public ProductRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<IEnumerable<Product>> GetAllAsync()
        => await _context.Products.ToListAsync();

    public async Task<Product?> GetByIdAsync(int id)
        => await _context.Products.FindAsync(id);

    public async Task AddAsync(Product product)
    {
        await _context.Products.AddAsync(product);
        await _context.SaveChangesAsync();
    }
}

// API/Program.cs — enregistrement
builder.Services.AddScoped<IProductRepository, ProductRepository>();
// Pour les tests : remplacer par une implémentation mock
// builder.Services.AddScoped<IProductRepository, FakeProductRepository>();
```

---

## Tests unitaires — isolés sans base de données

```csharp
// Tests/Application/CreateProductHandlerTests.cs
public class CreateProductHandlerTests
{
    // Mock du repository — aucune base de données nécessaire
    private readonly Mock<IProductRepository> _repoMock;
    private readonly CreateProductHandler _handler;

    public CreateProductHandlerTests()
    {
        _repoMock = new Mock<IProductRepository>();
        _handler  = new CreateProductHandler(_repoMock.Object);
    }

    [Fact]
    public async Task Handle_ValidProduct_ShouldCallRepositoryAdd()
    {
        // Arrange
        var command = new CreateProductCommand("Test Product", 99.99m);

        // Act
        await _handler.Handle(command, CancellationToken.None);

        // Assert
        _repoMock.Verify(
            r => r.AddAsync(It.Is<Product>(p =>
                p.Name  == "Test Product" &&
                p.Price == 99.99m
            )),
            Times.Once
        );
    }

    [Fact]
    public async Task Handle_EmptyName_ShouldThrowValidationException()
    {
        var command = new CreateProductCommand("", 10m);

        await Assert.ThrowsAsync<ValidationException>(
            () => _handler.Handle(command, CancellationToken.None)
        );

        // Vérifier que le repository n'a jamais été appelé
        _repoMock.Verify(r => r.AddAsync(It.IsAny<Product>()), Times.Never);
    }
}
```

---

## Frontend Angular — consommation propre de l'API

```typescript
// features/products/services/product.service.ts
@Injectable({ providedIn: 'root' })
export class ProductService {
  private readonly apiUrl = '/api/products';

  constructor(private http: HttpClient) {}

  getAll(): Observable<Product[]> {
    return this.http.get<Product[]>(this.apiUrl);
  }

  create(product: CreateProductDto): Observable<Product> {
    return this.http.post<Product>(this.apiUrl, product);
  }
}

// features/products/components/product-list/product-list.component.ts
@Component({
  selector: 'app-product-list',
  changeDetection: ChangeDetectionStrategy.OnPush,  // performance
  template: `
    <div *ngIf="products$ | async as products; else loading">
      <app-product-card
        *ngFor="let p of products; trackBy: trackById"
        [product]="p">
      </app-product-card>
    </div>
    <ng-template #loading><app-spinner /></ng-template>
  `
})
export class ProductListComponent {
  products$ = this.productService.getAll();
  trackById = (_: number, p: Product) => p.id;
  constructor(private productService: ProductService) {}
}
```

---

## Ce que j'ai appris

La Clean Architecture révèle sa valeur au moment d'écrire les tests.
Si le handler `CreateProductHandler` dépendait directement d'`AppDbContext`
(Entity Framework), tester ce handler nécessiterait une vraie base de données
ou un in-memory database — lent, fragile, et couplé à EF Core.

Avec l'interface `IProductRepository`, on remplace l'implémentation par un mock
en une ligne. Le test est rapide, déterministe, et valide la logique métier
indépendamment de tout détail technique. C'est la preuve que l'architecture
est correcte : si les tests unitaires sont faciles à écrire, les dépendances
sont bien orientées.

---

*Projet réalisé dans le cadre de ma formation ingénieur — ENSET Mohammedia*
*Par **Abderrahmane Elouafi** · [LinkedIn](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/) · [Portfolio](https://my-first-porfolio-six.vercel.app/)*
