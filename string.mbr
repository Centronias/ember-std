struct String {
    chars: &Char,
    len: Uint,
}

impl String {
    fn empty(): Self {
        Self {
            chars: ::mem::alloc<char>(0),
            len: 0
        }
    }

    /// Creates a new [String], copying [chars] into it.
    fn new(chars: &Char): Self {
        let c = ::mem::alloc<Char>(chars.size);
        ::mem::copySlice(chars, c);
        Self {
            chars: c,
            len: 0,
        }
    }

    fn free(self) {
        ::mem::free(self.chars);
    }

    /// Appends a copy of the contents of [more] to the end of [self].
    fn append(self, more: &Char) {
        if self.len + more.size > self.chars.size {
            // Need to allocate more space
            let chars = ::mem::alloc<Char>(self.chars.len + more.size);
            ::mem::copySlice(self.chars[..self.len], chars);
            ::mem::free(self.chars);
            ::mem::copySlice(more, chars[self.len..])
            self.chars = chars;
            self.len = self.len + more.size;
        } else {
            ::mem::copySlice(
                more
                self.chars[self.len..],
            );
        }
    }
}
