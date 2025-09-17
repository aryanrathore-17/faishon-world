                <li><a href="#" className="text-muted-foreground hover:text-primary">Shipping Info</a></li>
                <li><a href="#" className="text-muted-foreground hover:text-primary">Returns</a></li>
              </ul>
            </div>
            <div>
              <h3 className="text-lg font-semibold text-foreground mb-4">Newsletter</h3>
              <p className="text-muted-foreground mb-4">
                Subscribe to get special offers and fashion updates
              </p>
              <div className="flex gap-2">
                <input 
                  type="email" 
                  placeholder="Your email" 
                  className="flex-1 px-3 py-2 border border-border rounded-md"
                />
                <Button className="bg-primary hover:bg-primary/90">Subscribe</Button>
              </div>
            </div>
          </div>
          <div className="border-t border-border mt-8 pt-8 text-center text-muted-foreground">
            <p>&copy; 2024 FashionHub. All rights reserved.</p>
          </div>
        </div>
      </footer>
    </div>
  );
};
export default FashionEcommerce;
